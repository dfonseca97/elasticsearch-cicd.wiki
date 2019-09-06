# Making the app more maintainable

There are some aspects that can be better in the code, from a DevOps perspective. Applying these changes can make the code easier to maintain. 

## Indexing address

The way the app works, currently, is not efficient. The app looks for local addresses in order to index the files. This can make it difficult to use and also insecure. The users of the application should not have access to the elastic server to index documents. Changing the way the app indexes so that remote addresses can be used is recommended.

## Elastic Server Connection

The way the app connects to the server used to be a static address, in this case 'localhost', this was changed to an environment variable so that an elastic server located anywhere can be used by providing the address and port before starting the application.