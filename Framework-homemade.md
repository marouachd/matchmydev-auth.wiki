For our service authentication, we created a mini-framework.

A framework is a collection of files and directory customables, which helps developpers to create web application.  
Frameworks are typically associated with a specific programming language and are suited to different types of tasks.

## Modules

A module is a file containing related code. In javascript, we use the import and export keywords to share and receive functionalities respectively across different modules.
Each module manage one specific responsability.

### Init

Init is the first module used, it is like a conductor for all the others modules. 

### Router

Router creates route for link components between them.

### Components

Components creates independent and reusable bits of code and inject them into the right place in DOM. 

### Messages

Messages contents all the statics labels, and provides them for the others modules.
