Running enabler logic from IDE is convenient during development and testing.

This document is explaining procedure for EnablerLogicExample but you need to change it slightly to use it with your enabler logic.

In order to run EnablerLogic from your IDE you need to do following:

### 1. Mapping ports

**ATTENTION:** If you use docker directly (not using docker-machine) and docker is in the same machine as IDE then you can skip this step

- You need to map port from virtual machine (in docker-machine) to local computer.
  - ports 5671 and 5672 for symbiote-rabbitmq - needed for every enabler logic
  - port 8888 for symbiote-enablerconfig - needed for very enabler logic
  - port 8001 for symbiote-rh - needed for EnablerLogicEaxample for registering resources
  - port 8080 for symbiote-aam - not needed for EnablerLogicEaxample - can be used for creating new local user

- For Linux/Unix/Mac OSX run following commands each in different terminal:

```
$ docker-machine ssh default -L 0.0.0.0:5671:localhost:5671
$ docker-machine ssh default -L 0.0.0.0:5672:localhost:5672
$ docker-machine ssh default -L 0.0.0.0:8888:localhost:8888
$ docker-machine ssh default -L 0.0.0.0:8001:localhost:8001
```

- For Windows use [Putty](https://www.chiark.greenend.org.uk/~sgtatham/putty/) tool. [Here](https://websistent.com/how-to-use-putty-to-create-a-ssh-tunnel/) are instructions for port forwarding (mapping). 
  - E.g. for port 5671 configure putty like this:
    - Source port: 5671
    - Destination: localhost:5671

#### Docker on remote machine

Besides previous steps you need to forward ports from your local machine to remote machine. You will do that by following instructions:

- For Linux/Unix/Mac OSX - run command in separate terminals:

```
$ ssh -L 5671:localhost: 5671 user-name@remote-host
$ ssh -L 5672:localhost: 5672 user-name@remote-host
$ ssh -L 8888:localhost: 8888 user-name@remote-host
$ ssh -L 8001:localhost: 8001 user-name@remote-host
```

- For Windows - use Putty and make port forwarding
  - e.g. for port 5671 configure putty like this:
    - Source port: 5671
    - Destination: remote-host:5671

### 2. Create properties file for running in IDE 
Create property file `EnablerLogicProperties/EnablerLogicExample-localhost.properties` with following content:

```
logging.level.eu.h2020.symbiote=DEBUG
rabbit.replyTimeout=60000
enablerLogic.registrationHandlerUrl=http://localhost:8001
spring.rabbitmq.host=localhost
```
  - If your enabler logic name is different change the name of the file

### 3. Create file `docker-compose-swarm-enabler-local.yml` 
Copy file `docker-compose-swarm-enabler.yml` to `docker-compose-swarm-enabler-local.yml` and in new file add in appropriate place following:
```
...
services:
  symbiote-enablerconfig:
    secrets:
      - source: enablerdevconfig
        target: /home/EnablerConfigProperties/EnablerLogicExample-localhost.properties
...
secrets:
  enablerdevconfig:
    file: ./EnablerConfigProperties/EnablerLogicExample-localhost.properties
...
```

- Modify content of the file according to the name of the file in the step 2.

### 4. Running swarm stack
Instead of command for running stack now you need to use following command:

```
docker stack deploy -c docker-compose-swarm-enabler-local.yml -c docker-compose-ngrok-swarm-L1.yml  symbiote-enabler
```

  - Checking that configuration is OK
    - Look in log to see message similar to `Started EnablerConfigServiceApplication in 59.881 seconds (JVM running for 73.967)`
      
      run similar to this to see logs `docker logs symbiote-enabler_symbiote-enablerconfig.1.gp6sd79jss7yj1e48ug4ji297 -f`

    - send request to config server by running `curl http://localhost:8888/EnablerLogicExample/localhost | json_pp | grep spring.rabbitmq.host` or by using Postman to send HTTP GET to the same URL and find line with:

      Line: `spring.rabbitmq.host" : "localhost",`

      This means that Rabbit is configured at localhost as expected.
        - Change the URL to the name of custom enabler logic name if you have different name set in step 2

### 5. Creating Properties in Enabler Logic project

- In the root of the project create file `bootstrap.proparties` with following content:

```
spring.application.name=EnablerLogicExample
spring.cloud.config.uri=http://localhost:8888
spring.profiles.active=localhost
```

- Change `EnablerLogicExample` to the name of your custom enabler logic name if you have change it in step 2.

### 6. Running Enabler Logic in IDE

Run class with `main` method. In our example it is `eu.h2020.symbiote.ele.EnablerLogicExample`.