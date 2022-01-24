# Implementation Choices
The implementation of the project was performed using the C ++ language and using the OpenSSL v1.1.1 library (requirement 20). The code has been made as modular as possible using an OOP approach when possible especially for modules shared by both the client and the server. Communications between client and server have been implemented and managed with multi-threaded sockets following the indications indicated in the literature for correct programming.


## Skeleton of the Project

The project attached to this document is divided into different folders and files described below for completeness following the directory hierarchy.

Security-Message
* [Makefile](https://github.com/MarshaGomez/Security-Message/blob/main/Makefile)
     * [build/](https://github.com/MarshaGomez/Security-Message/tree/main/build) 
          * [server.out](https://github.com/MarshaGomez/Security-Message/tree/main/server.out) 
          * [client.out](https://github.com/MarshaGomez/Security-Message/tree/main/client.out) 
     * [src/](https://github.com/MarshaGomez/Security-Message/tree/main/src)
          * [client/](https://github.com/MarshaGomez/Security-Message/tree/main/src/client) 
               * [client.cpp](https://github.com/MarshaGomez/Security-Message/blob/main/src/client/client.cpp)
               * [client.h](https://github.com/MarshaGomez/Security-Message/blob/main/src/client/client.h)
               * [mainClient.cpp](https://github.com/MarshaGomez/Security-Message/blob/main/src/client/mainClient.cpp)
          * [server/](https://github.com/MarshaGomez/Security-Message/tree/main/src/server) 
               * [server.cpp](https://github.com/MarshaGomez/Security-Message/blob/main/src/server/server.cpp)
               * [server.h](https://github.com/MarshaGomez/Security-Message/blob/main/src/server/server.h)
          * [common/](https://github.com/MarshaGomez/Security-Message/tree/main/src/common)
               * [network.cpp](https://github.com/MarshaGomez/Security-Message/blob/main/src/common/network.cpp)
               * [network.h](https://github.com/MarshaGomez/Security-Message/blob/main/src/common/network.h)
               * [cryptography.cpp](https://github.com/MarshaGomez/Security-Message/blob/main/src/common/cryptography.cpp)
               * [cryptography.h](https://github.com/MarshaGomez/Security-Message/blob/main/src/common/cryptography.h)
               * [utility.cpp](https://github.com/MarshaGomez/Security-Message/blob/main/src/common/utility.cpp)
               * [utility.h](https://github.com/MarshaGomez/Security-Message/blob/main/src/common/utility.h)
               * [params.h](https://github.com/MarshaGomez/Security-Message/blob/main/src/common/params.h)
               * [context.h](https://github.com/MarshaGomez/Security-Message/blob/main/src/common/context.h)
     * [resources/](https://github.com/MarshaGomez/Security-Message/tree/main/resources/)
security
CA
Private_key
Public_key
images/
