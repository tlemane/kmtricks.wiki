### Task API

kmtricks exposes a basic task system for simple parallelization.

### Usage

```cpp
#include <iostream>
#include <kmtricks/public.hpp>
using namespace km;

class MyTask : public ITask
{
public:
  MyTask(int task_id)
    : ITask(0), m_task_id(task_id) // TaskPool uses a priority_queue backend, ITask(0) sets the priority level, high priority tasks are executed first.
  {}

  void preprocess () override
  {}

  void postprocess () override
  {}

  void exec () override
  {
     std::cout << std::to_string(m_task_id) << std::endl;
  }
private:
  int m_task_id;
};

int main(int argc, char* argv[])
{
  TaskPool pool(8); // 8 threads
  for (size_t i=0; i<50; i++)
    pool.add_task(std::make_shared<MyTask>(i));
  pool.join_all();
}

```