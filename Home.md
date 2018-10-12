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
- curl,
- wget
   
##### 1.3. Create folder for your deployment 
* `mkdir enabler` 
* change to that directory (e.g. `cd enabler`)
* unzip the configuration files to the directory from the _.zip_ downloaded earlier 
* copy the docker-compose files for the desired compliance level: 
  * [docker-compose-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-swarm-L1.yml) and [docker-compose-prod-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-prod-swarm-L1.yml) for L1 integration. Also, [docker-compose-ngrok-swarm-L1.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L1/docker-compose-ngrok-swarm-L1.yml) to run ngrok.
    * here are commands for downloading: 
```sh
$ wget https://github.com/symbiote-h2020/SymbioteCloud/raw/master/resources/docker/docker-compose/L1/docker-compose-swarm-L1.yml
$ wget https://github.com/symbiote-h2020/SymbioteCloud/raw/master/resources/docker/docker-compose/L1/docker-compose-prod-swarm-L1.yml
$ wget https://github.com/symbiote-h2020/SymbioteCloud/raw/master/resources/docker/docker-compose/L1/docker-compose-ngrok-swarm-L1.yml
```
  * [docker-compose-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-swarm-L2.yml) and [docker-compose-prod-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-prod-swarm-L2.yml) for L2 integration. Also, [docker-compose-ngrok-swarm-L2.yml](https://github.com/symbiote-h2020/SymbioteCloud/blob/master/resources/docker/docker-compose/L2/docker-compose-prod-swarm-L2.yml) to run ngrok.
    * here are commands for downloading: 
```sh
$ wget https://github.com/symbiote-h2020/SymbioteCloud/raw/master/resources/docker/docker-compose/L2/docker-compose-swarm-L2.yml
$ wget https://github.com/symbiote-h2020/SymbioteCloud/raw/master/resources/docker/docker-compose/L2/docker-compose-prod-swarm-L2.yml
$ wget https://github.com/symbiote-h2020/SymbioteCloud/raw/master/resources/docker/docker-compose/L2/docker-compose-ngrok-swarm-L2.yml
```
* Uncomment and configure the proxy settings in the docker compose files for L1/L2 (docker-compose-swarm-L1.yml, docker-compose-swarm-L2.yml) if you are behind a proxy.
* copy the docker-compose files enablers: 
  * [docker-compose-swarm-enabler.yml](https://github.com/symbiote-h2020/SymbioteEnabler/blob/master/resources/docker/docker-compose/enabler/docker-compose-swarm-enabler.yml) for generic enabler components and 
  * [docker-compose-swarm-enabler-custom.yml](https://github.com/symbiote-h2020/SymbioteEnabler/blob/master/resources/docker/docker-compose/enabler/docker-compose-swarm-enabler-custom.yml) for custom implementation of enabler logic.
  * here are commands for downloading: 
```sh
$ wget https://github.com/symbiote-h2020/SymbioteEnabler/raw/master/resources/docker/docker-compose/enabler/docker-compose-swarm-enabler.yml
$ wget https://github.com/symbiote-h2020/SymbioteEnabler/raw/master/resources/docker/docker-compose/enabler/docker-compose-swarm-enabler-custom.yml
```
* In some YML files are parts that are configuring PROXY. If you use proxy it should be uncommented and changed according to your proxy server and if you do not use it please comment those parts by putting # in the beginning of line. Parameters related to proxy are: JAVA_HTTP_PROXY, JAVA_HTTPS_PROXY, JAVA_SOCKS_PROXY and JAVA_NON_PROXY_HOSTS.

### 2. Configuring and starting components depending on your preferred deployment

Here is table with instructions based on preferred deployment:

| Environment  | docker directly (on linux) | docker-machine |
| --- | --- | --- |
| **production environment** | [section 2.1](#21-production-without-docker-machine-boot2docker) | [section 2.2](#22-production-with-docker-machine-boot2docker) |
| **hackathon environment (ngrok)** | [section 2.3](#23-hackathon-without-docker-machine-boot2docker) | [section 2.4](#24-hackathon-with-docker-machine-boot2docker) |

##### 2.1. _Production, without docker-machine (boot2docker)_
1. Obtain certificate as described in https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2111-obtaining-the-ssl-certificate
 
   * Create dir nginx-certificates    
    `$ mkdir nginx-certificates`

   * Copy certificates to nginx-certificates     
    `$ sudo cp /etc/letsencrypt/live/{your domain}/fullchain.pem nginx-certificates`     
    `$ sudo cp /etc/letsencrypt/live/{your domain}/privkey.pem nginx-certificates`

     
2. Run `docker swarm init` if the node is not a swarm manager. We use the swarm mode so that secrets are encrypted during transit and at rest. Docker secrets are only available to swarm services and not to standalone containers.
3. Run:
   * `docker stack deploy --compose-file docker-compose-swarm-L1.yml --compose-file docker-compose-prod-swarm-L1.yml  --compose-file docker-compose-swarm-enabler.yml  --compose-file docker-compose-swarm-enabler-custom.yml symbiote-enabler` to deploy the application in L1 compliance or 
   * `docker stack deploy --compose-file docker-compose-swarm-L2.yml --compose-file docker-compose-prod-swarm-L2.yml --compose-file docker-compose-swarm-enabler.yml --compose-file docker-compose-swarm-enabler-custom.yml symbiote-enabler` for L2 compliance. 
You can change the name of the service stack (symbiote-enabler) to be used.

4. You can run:
   * `docker stack ls` to list the stack and check the number of services used.
   * `docker image ls` to check that all images have been created. It may take a while to pull all the images from DockerHub for the first time.
   *  `docker service ls` to list the services and check their status. Wait until the actual number of tasks (replicas) for
each service is not 0.
   * `docker logs <container_name> -f` to get access to and follow the logs of a service. A component is ready when a message similar to 'Started <component_name> in 105.045 seconds (JVM running for 112.933)' appears in the logs of the container.
   * `sudo service docker restart` to restart the docker service if needed and repeat the steps.
5. Run `docker stack rm symbiote-enabler` to stop the application and remove the service stack. Services, networks, and secrets associated with the stack will be removed.
6. You can run `docker swarm leave --force` to leave the swarm. 

##### 2.2. _Production, with docker-machine (boot2docker)_     
1. Obtain certificate as described previously in Section 2.1.1
2. The following command maps
   * port 443 in default docker-machine (localhost:443) to
   * local computer at port 443 on all interfaces (0.0.0.0:443)     
    `docker-machine ssh default -L 0.0.0.0:443:localhost:443`
3. Run steps 2-6 as described previously in Section 2.1.

##### 2.3. _Hackathon, without docker-machine (boot2docker)_    
Before starting with hackathon environment you need to install ngrok (https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2121-ngrok).
1. Run 
   * `docker stack deploy --compose-file docker-compose-swarm-L1.yml --compose-file docker-compose-ngrok-swarm-L1.yml --compose-file docker-compose-swarm-enabler.yml  --compose-file docker-compose-swarm-enabler-custom.yml symbiote-enabler` to deploy the application in L1 compliance or 
   * `docker stack deploy --compose-file docker-compose-swarm-L2.yml --compose-file docker-compose-ngrok-swarm-L2.yml --compose-file docker-compose-swarm-enabler.yml  --compose-file docker-compose-swarm-enabler-custom.yml symbiote-enabler` for L2 compliance. 
2. You can run:
   * `docker stack ls` to list the stack and check the number of services used.
   * `docker image ls` to check that all images have been created. It may take a while to pull all the images from DockerHub for the first time.
   * `docker service ls` to list the services and check their status. Wait until the actual number of tasks (replicas) for
each service is not 0.
   * `docker logs <container_name> -f` to get access to and follow the logs of a service. A component is ready when a message similar to 'Started <component_name> in 105.045 seconds (JVM running for 112.933)' appears in the logs of the container.
   * `sudo service docker restart` to restart the docker service if needed and repeat the steps.
3. Run `docker stack rm symbiote-enabler` to stop the application and remove the service stack. Services, networks, and secrets associated with the stack will be removed.

##### 2.4. _Hackathon, with docker-machine (boot2docker)_  
Before starting with hackathon environment you need to install ngrok (https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2121-ngrok).
1. If ngrok URL is different then in core then you have to change it and download new configuration.zip Here are instructions:
    * Update ngrok link in administration in core (see [instructions](https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.1-Configuration-of-NGINX#2122-updating-platform-registration))
    * Download configuration.zip as stated in [Section 1.1](#11-register-user-and-configure-your-platform)
    * unzip the configuration files to the enabler directory from the .zip downloaded in previous step
1. Start docker-machine by running `docker-machine start default`. Default is the name of virtual machine.
2. Set environment variables by running `docker-machine env default` and run last line that is on the screen. Setting environment variables depends on your computer where you run docker-machine. 
3. Run `docker swarm init` if the node is not a swarm manager.
4. Run `docker-machine ssh default -L 0.0.0.0:8102:localhost:8102`.
5. Run
   * `docker stack deploy --compose-file docker-compose-swarm-L1.yml --compose-file docker-compose-ngrok-swarm-L1.yml --compose-file docker-compose-swarm-enabler.yml  --compose-file docker-compose-swarm-enabler-custom.yml symbiote-enabler` to deploy the application in L1 compliance or 
   * `docker stack deploy --compose-file docker-compose-swarm-L2.yml --compose-file docker-compose-ngrok-swarm-L2.yml --compose-file docker-compose-swarm-enabler.yml  --compose-file docker-compose-swarm-enabler-custom.yml symbiote-app` for L2 compliance. 
6. You can run:
   * `docker stack ls` to list the stack and check the number of services used.
   * `docker image ls` to check that all images have been created. It may take a while to pull all the images from DockerHub for the first time.
   * `docker service ls` to list the services and check their status. Wait until the actual number of tasks (replicas) for
each service is not 0.
   * `docker logs <container_name> -f` to get access to and follow the logs of a service. A component is ready when a message similar to 'Started <component_name> in 105.045 seconds (JVM running for 112.933)' appears in the logs of the container.
   * `sudo service docker restart` to restart the docker service if needed and repeat the steps.
6. Run `docker stack rm symbiote-enabler` to stop the application and 
remove the service stack. Services, networks, and secrets associated 
with the stack will be removed.

##### 2.5. [Manage resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/2.8-Manage-resources)

### 3. [Test integrated resource](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3-Test-integrated-resource)
##### 3.1. [Security](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.1-Security)
##### 3.2. [Search for resources](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.2-Search-for-resources)
##### 3.3. [Obtaining resource access URL](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.3-Obtaining-resource-access-URL)
##### 3.4. Accessing enabler resources
General instructions for accessing resources are [here](https://github.com/symbiote-h2020/SymbioteCloud/wiki/3.4-Accessing-the-resource-and-actuating-and-invoking-service-for-default-(dummy)-resources)

Instructions for accessing enabler resources from [EnablerLogicExample](https://github.com/symbiote-h2020/EnablerLogicExample) are [here](https://github.com/symbiote-h2020/SymbioteEnabler/wiki/Accessing-EnablerLogicExample-resources).

### 4. [Creating Custom Enabler Logic](https://github.com/symbiote-h2020/EnablerLogic)

### 5. [Resource Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5-Resource-Description-Examples)
##### 5.1. [JSON Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5.1-JSON-Description-Examples)
##### 5.2. [RDF Description Examples](https://github.com/symbiote-h2020/SymbioteCloud/wiki/5.2-RDF-Description-Examples)