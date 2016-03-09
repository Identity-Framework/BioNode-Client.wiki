Since BioNode is a linked-data application it makes sense to build it and test it in a distributed environment. However maintaining and configuring servers for this can be a costly and time expensive endeavor. So, instead we use Docker to simulate the distributed nature of the application.

We have two Docker containers, one for the client/web application and one for the Jena Reasoner.

### Client/webapp container spec
- Ubuntu 14.04 image
- Services
  - Node.js
  - npm
  - express
  - Apache Thrift?

### Jena
- Ubuntu 14.04
- Service
  - Java
  - Apache Jena
  - Apache Thrift?

Each container will have an associated dockerfile which other developers/testers may simply run to build the disposable containers running the respective services.
