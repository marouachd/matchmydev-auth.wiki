The authentification architecture is composed of 3 layers : Single Sign On : SSO

# -First Layer is named 'presentation':
The presentation layer represents the interface that will be displayed to the client to allow him to access the application.
Authentication is the process of recognizing a user's identity. It runs at the start of an application and validates users to ensure that they meet all security requirements.

# -Second Layer is named 'API':

1. The customer goes to the application requiring authentication.
2. The application redirects it to the server
3. The server validates the authenticity of the client, usually by checking a username and
of a password.
4. If the authentication succeeds, the server sends the client back to the application, with a ticket of
department .
5. The application validates the ticket by communicating with the server through a connection secure.
6. The server then gives the application the reliable information that the user is authenticated with hit.

# -Third layer is named Data:
Names and passwords stocked in the database of all users of the application.
 
## Schema
![20221019_165159](https://user-images.githubusercontent.com/113924387/196726947-cc988b9d-ab3b-405f-8b1e-258104d4e1fe.jpg)