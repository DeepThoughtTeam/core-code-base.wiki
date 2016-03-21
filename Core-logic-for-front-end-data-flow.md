1. User submit a task form to the web server backend. Web server will store corresponding file content and metadata as well to either database/filesystem.

2. Webserver provide retrieval APIs to allow both front-end user and TensorFlow App server to get the stored task content.

3. TensorFlow App Server will get the content by using the given file download APIs on the web server side to run the job. Push the request to update the existing item for the task information. The web server will process this incoming request and generate new content to the user.

4. When the user check out the job status after the three steps above, the information has been updated to the latest one.