On the web server side, there are 2 customized data models(database table), which are FileBase and Task. The overall structure are listed below.

### FileBase

author | name | type | content |
------------ | ------------- | ------------ | ------------
Foreign key to the builtin User model | The file name  | Customized file type in enum string | The file content on disk 

### Task

**author**: Foreign key to the builtin User model
 
**name**: The file name

**train_in**: The FileBase instance for input training data

**train_out**: The FileBase instance for output training data
 
**test_in**: The FileBase instance for input test data
 
**test_out**: The FileBase instance for output test data

**model**: The FileBase instance for generated model

**parameter**: The FileBase instance for input parameter

**create_time**: The create time

**finish_time**: The finish time, also the elapsed time.

**completed_status**: Indicate the task status