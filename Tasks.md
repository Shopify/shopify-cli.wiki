Tasks are grouped sets of functionality that can be called from your commands. There can be several reasons to use a task. 

- **Prerequisite Tasks** A `prerequisite_task` declaration on a command will run that task before a command is called so that you can group environment validations before your commands so that when your command is invoked, you can be certain of the state of the environment. 
- **Shared Functionality** often, there is shared code between commands and this can be captured in a task to reduce this complexity.
- **Capture Business Process** If may be easier to test your business logic, completely away from presentation logic. Tasks can better support this.