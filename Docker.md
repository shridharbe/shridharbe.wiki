### Copy files from container to localhost:

`docker cp f42e58a6770d:/camunda/lib/ /home/guest/Documents/shridhar/lib`

### Copy file from localhost to container:

`docker cp /home/guest/.m2/repository/com/oracle/ojdbc/ojdbc8/19.3.0.0/ojdbc8-19.3.0.0.jar 0433a4978a67bdf71aa5fc58b8fbf015c14a5dbfafd42ac26be023866e8d735e:camunda/lib`


### Start a container and connect to localhost:

`docker run -dp 8080:8080 --network="host" camunda/camunda-bpm-platform:latest`


## Build custom docker image:

Dockerfile
```
FROM camunda/camunda-bpm-platform:latest
COPY lib/ojdbc8-19.3.0.0.jar /camunda/lib
COPY conf/bpm-platform.xml /camunda/conf
```