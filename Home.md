## ATMI++ is a C++ wrapper of Tuxedo's ATMI library. 

The ATMI library comes as a set of libraries, ATMI++ offers a c++ wrapping of these libraries. Using c++ makes it easier to write Tuxedo transactions.

Tuxedo (Transactions for Unix, Extended for Distributed Operations) is a middleware platform used to manage distributed transaction processing in distributed computing environments. Tuxedo is a transaction processing system or transaction-oriented middleware, or enterprise application server for a variety of systems and programming languages. Developed by AT&T in the 1980s, it became a software product of Oracle Corporation in 2008.

ATMI, for Application-to-Transaction Monitor Interface, is the main API for the Tuxedo system. It includes transaction management functions (routines, verbs); request/response, conversational, queuing, and publish-and-subscribe message-handling functions; service interface functions; and buffer management functions for distributed application communication. 

## What it offers

ATMI++ is a set of 3 libraries :
* libatmi++.a
* libcltatmi++.a
* libfml++.a

Plus a library of utility classes (libatmiutl++.a) which implements goodies such as Threading and Socket handling.

_Tuxedo can be downloaded [here](http://www.oracle.com/technetwork/middleware/tuxedo/downloads/index.html)._

## Sample client and server programs

This library comes with a set of samples that are used to debug and demonstrate how this material can be used (more [here](Samples programs) ). Of course this is meant for dinosaurs like me who are still using this old stuff :-) .