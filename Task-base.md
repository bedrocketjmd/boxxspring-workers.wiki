### Task Base
- When the worker receives a payload `process_payload( payload )`, it attempts to read the task, and throws an error if the task can't be retrieved or if there's a SignalException.

- If the task is valid, it is delegated to `process_task( task )`, which is defined in each individual worker.

- The default task_state for a task received by the worker is `idle`.

- The methods below are available to workers inheriting from `Boxxspring::Worker::TaskBase`:
   + `task_write(task)`: Updates the task in the database with new values assigned to task attributes & returns the task.

   + `task_write_state(task, state, message)`: Updates the task state and message with the arguments and returns the updated task.