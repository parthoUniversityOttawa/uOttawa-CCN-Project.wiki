# Implementation of Client- Server Architecture using Linux Socket programming (API)
## Abstract:
We have developed a “Chat based application” which is the implementation of Client-server based Architecture. In this implementation we have used C++ as core programming language and Linux Socket’s Application Programming Interface (API) for Inter-Process communication between two of our developed application used in Chat App. 
We will further describe our application’s functionality along with the user manual to operate our application.

## Introduction:
Implementing a Chat application gaves us the opportunity to apply the learnings from Computer Communication Network course [ELG 5374] that in turned helped us in designing and implementing a network-based application. Development of this chat application aided us in understanding network protocol layer such as, Transport control protocol (TCP) and its implementation using Linux Socket API. 
Associated Work/Background:
“Chat App” – deals with exchange of data within Inter-domain space of the system. The application consists of two programs called “app1C” and “app2S” that are capable for full-duplex communication.

### “app1C”: 
* This program acts as a client in our client-server architecture model
* In the “main” function “initialize” function is called for the following reason:
  * getting socket file descriptor (FD) using “socket” Linux socket API with SOCK_STREAM for reliable, two-way,connection-based byte streams.
  * populate server address information with loopback ip – 127.0.0.1 and port 8080, which will be used in “connect” Linux socket API.
* Call “execute” function to call “connect”- Linux socket API in order to connect with the Server, in our case “app2S”.
* If the connection with server (app2S) is successful, we spawn 2 threads, namely: 
  * Receiver thread (receive (void *arg)) : 
     * Use of “read” Linux socket API.
     * responsible for receiving information that is coming from Server “app2S”.
     * Displaying, received information on the console.
  * Dispatcher thread (dispatcher (void *arg)):
     * Use of “send” Linux socket API
     * Responsible for delivering information to “app2S”
*Function like “appGoesOffline” ,”sendThreadExit” , “receiveThreadExit” are the function responsible for closing Linux sockets during the event of:
    * termination of connection from app2S 
    * interrupt signals from operating system.

### “app2S”: 
* This program acts as a Server in our client-server architecture model.
* In the “main” function “initialize” function is called for following reason:
   * Get socket FD (sockfd ) with SOCK_STREAM For reliable, two-way, connection-based byte streams.
   * Call “setsockopt” to allocate buffer space,control timeouts and permit socket data broadcasts
   * Specifying server information by setting it to operate on 127.0.0.1 at port 8080, these information are populated in “sockaddr” structure. 
   * Call “bind”, this will assigns the address specified in “sockaddr” structure along with socket file descriptor 
   * Call “listen” , this will marks the socket referred to by sockfd  as a passive socket, that is, as a socket that will be used to accept incoming connection
* Call “execute” function to call “accept”, this will extract the first connection request on the queue of pending connections for the listening socket, sockfd, creates a new connected socket, and returns a new file descriptor referring to that socket
* If the connection with client (app2C) is successful, we spawn 2 threads, namely: 
   * Receiver thread (recieve(void *arg)) : 
     * Use of “read” Linux socket API.
     * responsible for receiving information that is coming from Server “app2S”.
     * Displaying received information on the console.
   * Dispatcher thread (dispatcher(void *arg)):
     * Use of “send” Linux socket API
      * Responsible for delivering information to “app2S”
* Function like “appGoesOffline” ,”sendThreadExit” , “receiveThreadExit” are the function responsible for closing Linux sockets during the event of:
   * termination of connection from app2S / interrupt signals from operating system.

## Limitation:
* Applications are designed to handle – 1024 Byte of data

## Operating Manual:
* $ sh run.sh // compile our programs app1 and app2 and will generate executable namely:
 * app1C
 * app2S
* Open two terminal and execute following command :
 * ./app2S (terminal 1)
 *./app1C (terminal 2)
* If app2S and app1C gets connected you can start writing message in any of the terminal and you can see how the information are received and transfer across these application	.

## Conclusion:
We could successfully develop an application that facilitated our understanding of the inter-process communication using TCP socket. Furthermore, we could demonstrate our learning from the course: Computer Communication Network course [ELG 5374] by developing above Chat application.
