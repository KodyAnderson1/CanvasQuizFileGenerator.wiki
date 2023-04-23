| Service        | Language   | Framework | Description                                                                                             |
|----------------|------------|-----------|---------------------------------------------------------------------------------------------------------|
| Client         | JavaScript | React     |                                                                                                         |
| Authentication | Java       | Spring    | Authenticates User. Once Authenticated, a JWT will be attached to the user for access to other services |
| API Gateway    | Java       | Spring    | Routes requests from client based on endpoint.                                                          |
| File Formatter | Python     | Flask     | Handles formatting of JSON Quiz objects into other formats.                                             |
| HTML Parsing   | Python     | Flask     | Handles parsing raw HTML into a quiz object and then JSON                                               |
| DB Service     | Java       | Spring    | Handles all access to File Storage                                                                      |