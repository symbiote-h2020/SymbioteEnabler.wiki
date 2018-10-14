Running enabler logic from IDE is convenient during development and testing.

This document is explaining procedure for EnablerLogicExample but you need to change it slightly to use it with your enabler logic.

In order to run EnablerLogic from your IDE you need to do following:

1. Create properties file for running in IDE. Name the property file `EnablerLogicExample-localhost.properties` with following content:

```
logging.level.eu.h2020.symbiote=DEBUG
rabbit.replyTimeout=60000
enablerLogic.registrationHandlerUrl=http://localhost:8001
spring.rabbitmq.host=localhost
```
  - This file is fine if you run docker in the same machine as IDE
  - If your docker is on remote machine you need to change `localhost` to the name of remote machine.

2. Copy file `docker-compose-swarm-enabler.yml` to `docker-compose-swarm-enabler-local.yml` and in new file add in appropriate place following:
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

3. Running swarm stack. Instead of command for running stack now you need to use following command:

```
docker stack deploy -c docker-compose-swarm-enabler-local.yml -c docker-compose-ngrok-swarm-L1.yml  symbiote-enabler
```

4. 
