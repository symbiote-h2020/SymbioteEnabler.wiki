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

### 1. Preparation steps

##### 1.1. [Register user and configure your platform](https://github.com/symbiote-h2020/SymbioteCloud/wiki/1.1-Register-user-and-configure-platform-in-symbIoTe-Core). 
When registering enabler make sure that the **Type** is **Enabler**.

When getting the platform configuration you have to enter the following options:    
* Compliance Level: L1 or L2 (depending on the compliance level desired)
* Deployment Type: Docker

##### 1.2. Install prerequisites: 
- docker (18.03.x), 
- docker-compose (1.21.x), 
- docker-machine (0.14.x),
- bash, 
- curl
   
##### 1.3. Create folder for your deployment 
* `mkdir enabler` 
* change to that directory (e.g. `cd enabler`)
* unzip the configuration files to the directory from the _.zip_ downloaded earlier 
* copy the docker-compose files for the desired compliance level: 
  * [docker-compose-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-swarm-L1.yml) and [docker-compose-prod-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-prod-swarm-L1.yml) for L1 integration. Also, [docker-compose-ngrok-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-ngrok-swarm-L1.yml) to run ngrok.
  * [docker-compose-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-swarm-L2.yml) and [docker-compose-prod-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-prod-swarm-L2.yml) for L2 integration. Also, [docker-compose-ngrok-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-prod-swarm-L2.yml) to run ngrok.
* Uncomment and configure the proxy settings in the docker compose files for L1/L2 (docker-compose-swarm-L1.yml, docker-compose-swarm-L2.yml) if you are behind a proxy.
* copy the docker-compose files enablers: 
  * [docker-compose-swarm-enabler.yml](https://github.com/symbiote-h2020/SymbioteEnabler/blob/master/resources/docker/docker-compose/enabler/docker-compose-swarm-enabler.yml) for generic enabler components and 
  * [docker-compose-swarm-enabler-custom.yml](https://github.com/symbiote-h2020/SymbioteEnabler/blob/master/resources/docker/docker-compose/enabler/docker-compose-swarm-enabler-custom.yml) for custom implementation of enabler logic.

### 2. Configuring and starting components depending on your preferred deployment

Here is table with instructions based on preferred deployment:

| Environment  | docker directly (on linux) | docker-machine |
| --- | --- | --- |
| **production environment** | section 2.1 | section 2.2 |
| **hackathon environment (ngrok)** | section 2.3 | section 2.4 |




...
**UNDER CONSTRUCTION**