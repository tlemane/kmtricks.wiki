TODO AJOUTER EXPLICATIONS

This example shows how to use kmtricks and its API to build a simple tool for computing jaccard similarity between samples. It uses kmtricks to obtain counted partitions and then streams them using kmtricks API to compute jaccard similarity based on k-mer counts.
The above code is absolutely not optimal, the goal is just to show a simple example.

## A. Count partitions with kmtricks pipeline

```bash
> kmtricks pipeline --file fof.txt --run-dir ./km_dir --kmer-size 20 \
                    --mode kmer:count:bin --nb-partitions 4 --lz4 --until count
```

## B. Use kmtricks API

### 1. Build JaccardObserver that inherits from IMergeObserver<MAX_K, MAX_C>

The idea here is to build a class which will be in charge of computing the Jaccard index by process each line of a streamed count matrix. Merging is achieved by `KmerMerger` which has a method that accepts an `IMergeObserver` and then call `IMergerObserver::process` on each solid line of the streamed matrix. 

```cpp
#define WITH_KM_IO
#include <kmtricks/public.hpp>

template<size_t MAX_K, size_t MAX_C>
class JaccardObserver : public km::IMergeObserver<MAX_K, MAX_C>
{
  using count_type = typename km::selectC<MAX_C>::type;
public:
  JaccardObserver(size_t nb_samples)
    : nb_samples(nb_samples)
  {
    m_matrix.resize(nb_samples, std::vector<double>(nb_samples, 0.0));
    m_shared_kmers.resize(nb_samples, std::vector<uint64_t>(nb_samples, 0));
    m_solid_per_sample.resize(nb_samples, 0);
  }
  
  // this method is called by KmerMerger on each solid line, it records the counts of shared k-mers between samples.
  void process(km::Kmer<MAX_K>& kmer, std::vector<count_type>& counts) override 
  {
    // use a mutex here because we will stream several sub-matrices in parallel (one stream per partition)
    std::unique_lock<std::mutex> lock(m_mutex); 
    for (size_t i=0; i<nb_samples; i++)
    {
      m_solid_per_sample[i] += counts[i];
      for (size_t j=i+1; j<nb_samples; j++)
      {
        m_shared_kmers[i][j] += counts[i];
        m_shared_kmers[j][i] += counts[j];
      }
    }
  }

  // When matrix streaming is done, this method compute the jaccard index.
  void compute_distance()
  {
    for (size_t i=0; i<nb_samples; i++)
    {
      for (size_t j=0; j<nb_samples; j++)
      {
        uint64_t num = m_shared_kmers[i][j] + m_shared_kmers[j][i];
        uint64_t den = m_solid_per_sample[i] + m_solid_per_sample[j];
        if (den == 0)
          m_matrix[i][j] = 1.0;
        else
          m_matrix[i][j] = 1.0 - (static_cast<double>(num) / static_cast<double>(den));
      }
    }
  }

  // Write the jaccard matrix on a file
  void write(const std::string& path)
  {
    std::ofstream out(path, std::ios::out);
    for (size_t i=0; i<nb_samples; i++)
    {
      for (size_t j=0; j<nb_samples; j++)
      {
        out << m_matrix[i][j] << " ";
      }
      out << "\n";
    }
  }

private:
  size_t nb_samples;
  std::mutex m_mutex;
  std::vector<std::vector<uint64_t>> m_shared_kmers;
  std::vector<uint64_t> m_solid_per_sample;
  std::vector<std::vector<double>> m_matrix;
};

// KmerMerge accepts a std::shared_ptr<IMergeObserver<MAX_K, MAX_C>>, so define a custom type for convenience
template<size_t MAX_K, size_t MAX_C>
using obs_t = std::shared_ptr<JaccardObserver<MAX_K, MAX_C>>;
```

### 2. Build a JaccardTask that inherits from ITask

```cpp
template<size_t MAX_K, size_t MAX_C>
class JaccardTask : public km::ITask
{
public:
  JaccardTask(std::vector<std::string>& paths,
              std::vector<uint32_t>& abundance_min,
              size_t kmer_size,
              obs_t<MAX_K, MAX_C> obs) // each task shares the same JaccardObserver
    : ITask(0), m_paths(paths), m_ab_min(abundance_min), m_kmer_size(kmer_size), m_obs(obs)
  {}

  void preprocess() override {}
  void postprocess() override {}
  void exec() override
  {
    // Build a KmerMerger
    km::KmerMerger<MAX_K, MAX_C> merger(m_paths, m_ab_min, m_kmer_size, 1, 0);
    // Merge using JaccardObserver
    merger.merge(m_obs);
  }

private:
  std::vector<std::string>& m_paths; // partition paths (ex: p0/D1 p0/D2 p0/D3 p0/D4)
  std::vector<uint32_t>& m_ab_min; // one abundance threshold per sample
  size_t m_kmer_size;
  obs_t<MAX_K, MAX_C> m_obs; // The JaccardObserver
};
```

### 3. Create a functor JaccardEntryPoint to allows k-mer implementation selection at runtime

```cpp
template<size_t MAX_K>
struct JaccardEntryPoint
{
  void operator()(const std::vector<std::string>& idx, const std::string& dir, size_t kmer_size, size_t nb_parts, size_t threads)
  {
    // Create a TaskPool
    km::TaskPool pool(threads);
    
    // Same abundance threshold for each sample (2)
    std::vector<uint32_t> thresholds(idx.size(), 2);

    // Create the JaccardObserver
    obs_t<MAX_K, 255> obs = std::make_shared<JaccardObserver<MAX_K, 255>>(idx.size());

    // For each partition
    for (size_t p=0; p<nb_parts; p++)
    {
      // Build a vector of paths, corresponding to equivalent partition paths
      std::vector<std::string> paths;
      for (auto& id: idx)
      {
        std::stringstream ss;
        ss << dir << "/counts/partition_" << p << "/" << id << ".kmer";
        paths.push_back(ss.str());
      }
      // Add a JaccardTask in the pool
      pool.add_task(std::make_shared<JaccardTask<MAX_K, 255>>(paths, thresholds, kmer_size, obs));
    }
    pool.join_all();

    // Compute the jaccard index
    obs->compute_distance();
    
    // Write the jaccard index
    obs->write("output_jaccard.txt");
  }
};

int main(int argc, char* argv[])
{
  if (argc < 6)
  {
    std::cerr << "Usage: jaccard <kmer_size> <nb_parts> <km_dir> <idx_file> <nb_threads>" << std::endl;
    exit(EXIT_FAILURE);
  }
  size_t kmer_size = std::stoll(argv[1]);
  size_t nb_parts = std::stoll(argv[2]);
  std::string kmdir = argv[3];
  std::string idx_path = argv[4];
  size_t threads = std::stoll(argv[5]);

  km::Timer jaccard_time;

  std::vector<std::string> sample_idx;
  std::ifstream in(idx_path, std::ios::in);
  for (std::string line; std::getline(in, line);)
    sample_idx.push_back(line);

  km::const_loop_executor<0, KMER_N>::exec<JaccardEntryPoint>(
    kmer_size, sample_idx, kmdir, kmer_size, nb_parts, threads);

  std::cerr << "Done in " << jaccard_time.elapsed<std::chrono::seconds>().count() << " seconds." << std::endl;
  return 0;
}
```