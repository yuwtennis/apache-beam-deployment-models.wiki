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
|BEAM_RELEASE|See [releases](https://github.com/apache/beam/branches/all?utf8=%E2%9C%93&query=release) (e.g _release-2.17.0_)|
|SDK_VERSION|See [sdk versions](https://beam.apache.org/documentation/runtime/environments/#buidling-container-images) (e.g _py37_)|
|FLINK_VERSION|See [flink versions](https://beam.apache.org/documentation/runners/flink/) (e.g _1.9_)|
|GCR_HOSTNAME|See [ostnames](https://cloud.google.com/container-registry/docs/pushing-and-pulling) (e.g _asia.gcr.io_)|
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
./gradlew :sdks:python:container:${SDK_VERSION}:docker -Pdocker-tag=${BEAM_RELEASE}
```

## 3. Build job server

```
./gradlew :runners:flink:${FLINK_VERSION}:job-server-container:docker -Pdocker-tag=${BEAM_RELEASE}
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