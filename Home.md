Enabler consists of:

- all components from [SymbioteCloud](https://github.com/symbiote-h2020/SymbioteCloud)
- EnablerResourceManager
- EnablerPlatformProxy
- DomainSpecificInterface (this is specific for each enabler)
- one or more EnablerLogic (project EnablerLogic is library for implementing specific one).

# Deploying enabler with Docker

There are two ways to run docker:

* directly (on linux)
* docker-machine (previously boot2docker) - this can not be used on virtual machine because docker-machine starts new virtual machine

This influences how to expose port in virtual machine to local machine. 

There are also 2 ways to expose ports and provide certificates:

* production environment
  * PRECONDITIONS: 
    * machine that you are deploying needs to have public IP address
    * machine needs to have valid DNS address
    * certificate for HTTPS need to be obtained (you can obtain free certificate by using Let’s Encrypt - will be explained later in document)
  * ports from docker containers will mapped only to localhost and only port 443 will be 
* hackaton (ngrok) environment
  * this is suitable for testing and to run everything in local machine
  * it is using ngrok tool to expose HTTPS port on the Internet