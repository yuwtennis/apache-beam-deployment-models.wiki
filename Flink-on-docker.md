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

In this instruction , I am using below environment variables.

|Variable|Value|
|--------|-----|
|SDK_VERSION|One of _java , sdk , py2 , py35 , py36 , py37_ (see https://beam.apache.org/documentation/runtime/environments/#buidling-container-images)|
|FLINK_VERSION|One of _1.7, 1.8, 1.9_ (see https://beam.apache.org/documentation/runners/flink/)|
|GCR_HOSTNAME|One of _gcr.io, us.gcr.io, eu.gcr.io, asia.gcr.io_ (see https://cloud.google.com/container-registry/docs/pushing-and-pulling)|
|PROJECT_ID|Your google cloud platform _project id_|

## Build Server
## 1. Clone beam repository

```
git clone https://github.com/apache/beam.git
cd beam
```

## 2. Build harness container

https://beam.apache.org/documentation/runtime/environments/#buidling-container-images

```
./gradlew :sdks:python:container:${SDK_VERSION}:docker
```

## 3. Build job server

```
./gradlew :runners:flink:${FLINK_VERSION}:job-server-container:docker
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
docker tag apachebeam/python${SDK_VERSION}_sdk:latest ${GCR_HOSTNAME}/${PROJECT_ID}/python${SDK_VERSION}_sdk:latest
```

### Tag job server image

```
e.g
docker tag apachebeam/flink${FLINK_VERSION}_job_server:latest ${GCR_HOSTNAME}/${PROJECT_ID}/flink${FLINK_VERSION}}_job_server:latest
```

## 6. Push image to container registry

https://cloud.google.com/container-registry/docs/pushing-and-pulling

### Push sdk

```
docker push ${GCR_HOSTNAME}/${PROJECT_ID}/python${SDK_VERSION}_sdk:latest
```

### Push job server

```
docker push ${GCR_HOSTNAME}/${PROJECT_ID}/flink${FLINK_VERSION}_job_server:latest
```

## Target Server
## 1. Pull image

```
docker pull ${GCR_HOSTNAME}/${PROJECT_ID}/python${SDK_VERSION}_sdk:latest
docker pull ${GCR_HOSTNAME}/${PROJECT_ID}/flink${FLINK_VERSION}_job_server:latest
```

## 2. Clone dev environment

```
git clone https://github.com/yuwtennis/beam-deployment.git
```

## 3. Starup docker compose

```
cd beam-deployment/flink-session-cluster/docker
docker compose up
```