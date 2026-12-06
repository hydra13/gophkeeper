# Technical specification

## GophKeeper password manager
### General requirements
GophKeeper is a client-server system that lets users reliably and securely store logins, passwords, binary data, and other private information.

The server must support the following operations.
* Register, authenticate, and authorize users.
* Store private data.
* Synchronize data across multiple authorized clients belonging to the same owner.
* Send private data to its owner on request.

The client must support the following operations.
* Authenticate and authorize users on a remote server.
* Access private data on request.

The following implementation decisions are up to the implementer.
* Creating, editing, and deleting data on the server or the client.
* The registration process for new users.
* The choice of storage system and data format.
* Securing data in transit and at rest.
* The protocol used by the client and server.
* Mechanisms for authenticating users and authorizing access to information.

Additional requirements
* The client must be distributed as a CLI application that runs on Windows, Linux, and Mac OS.
* The client must let the user retrieve the version and build date of the client binary.

Types of information stored
* Login/password pairs.
* Arbitrary text data.
* Arbitrary binary data.
* Bank card details.

Users must be able to store arbitrary text metadata with any type of data (for example, the website, person, or bank the data relates to, or a list of one-time activation codes).

### User interaction overview
The following scenarios describe basic ways users interact with the system. They are not exhaustive. The implementer decides how to handle individual scenarios such as resolving data conflicts on the server.

For a new user
1) The user obtains the client for their platform.
2) The user completes initial registration.
3) The user adds new data to the client.
4) The client synchronizes the data with the server.

For an existing user
1) The user obtains the client for their platform.
2) The user authenticates.
3) The client synchronizes the data with the server.
4) The user requests data.
5) The client displays the data to the user.

### Testing and documentation
Unit tests must cover **at least 70%** of the code across the entire system. Every exported function, type, and variable, as well as every package in the system, must have comprehensive documentation.
### Optional features
The following features are optional and help assess the implementer's expertise. The implementer may choose any number of them.
* Support for OTP (one-time password) data.
* Support for a terminal user interface (TUI).
* Use of a binary protocol.
* Functional and/or integration tests.
* A description of the client-server protocol in Swagger format.