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

### Running Docker container for development or testing:
#### Make sure you've installed Docker!
- You can do this on linux systems with `sudo apt-get install docker`.

#### Client Container
1. navigate to the `dev/clientcontainer/` directory of the source repo.
2. Now that you are there you should execute `docker build -t <imagename> .` which will build the docker image.
3. Now the docker image should have the BioNode client source code in it.
4. Run the container by executing the following `sudo docker run -d -p 127.0.0.1:80:3001 -v /Path/To/BioNode/:/bionode imagename` where `imagename` is the name of the image generated in the previous step.
5. Once the container is running you may make changes to the source and they will be reflected in the container.
6. You can then access the web application in the browser by navigating to `https://localhost:80`.

#### Jena Reasoner Container


