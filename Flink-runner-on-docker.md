# Prerequisite

## 1. Prepare Environment

https://github.com/apache/beam#getting-started

```
sudo apt-get install \
    openjdk-8-jdk \
    python-setuptools \
    python-pip \
    virtualenv
```

## 2. Login to remote container registry

https://cloud.google.com/container-registry/docs/advanced-authentication

# INSTRUCTION

### NOTICE This instruction assumes your using GCR as container registry

## Build Server
## 1. Clone beam repository

```
git clone https://github.com/apache/beam.git
cd beam
```

## 2. Build harness container

https://beam.apache.org/documentation/runtime/environments/#buidling-container-images

```
e.g
./gradlew :sdks:python:container:py37:docker
```

## 3. Build job server

```
e.g
./gradlew :runners:flink:1.9:job-server-container:docker
```

## 4. Confirm image

```
e.g
$ docker image list
REPOSITORY                       TAG                 IMAGE ID            CREATED             SIZE
apachebeam/flink1.9_job_server   latest              b4af5b0333eb        6 minutes ago       637MB
apachebeam/python3.7_sdk         2.19.0.dev          389a612b47d1        15 minutes ago      2.17GB
openjdk                          8                   f8146facf376        2 days ago          488MB
python                           3.7-stretch         97a08900e824        2 days ago          940MB
```

## 5. tag images

### Tag sdk image

```
e.g
docker tag apachebeam/python3.7_sdk:2.19.0.dev ${GCR_HOSTNAME}/${PROJECT_ID}/python3.7_sdk:2.19.0.dev
```

### Tag job server image

```
e.g
docker tag apachebeam/flink1.9_job_server:latest ${GCR_HOSTNAME}/${PROJECT_ID}/flink1.9_job_server:latest
```

## 6. Push image to container registry

https://cloud.google.com/container-registry/docs/pushing-and-pulling

### Push sdk

```
docker push ${GCR_HOSTNAME}/${PROJECT_ID}/python3.7_sdk:2.19.0.dev
```

### Push job server

```
docker push ${GCR_HOSTNAME}/${PROJECT_ID}/flink1.9_job_server:latest
```

## Target Server
## 1. Pull image

```
docker pull ${GCR_HOSTNAME}/${PROJECT_ID}/python3.7_sdk:2.19.0.dev
docker pull ${GCR_HOSTNAME}/${PROJECT_ID}/flink1.9_job_server:latest
```

## 2. Clone dev environment

```
git clone https://github.com/yuwtennis/beam-deployment.git
```

## 3. Starup docker compose

```
cd beam-deployment/flink-session-cluster
docker compose up
```