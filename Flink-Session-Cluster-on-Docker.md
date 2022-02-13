This page guides through how to create custom container for flink session cluster.

# Prerequisite

### 1. Prepare Environment

https://github.com/apache/beam#getting-started

* debian == 11.2
* python == 3.9.2
* [go](https://go.dev/doc/install) == 1.16.12
* docker-engine == 20.10.12

```
apt install python3-venv python3-pip
```

### 2. Login to remote container registry

https://cloud.google.com/container-registry/docs/advanced-authentication

# INSTRUCTION

### NOTICE Should be done with root user
### NOTICE This instruction assumes your using GCR as container registry

In this instruction , I am using below environment variables.

|Variable|Value|
|--------|-----|
|BEAM_RELEASE|See [beam releases](https://github.com/apache/beam/branches/all?utf8=%E2%9C%93&query=release) (e.g _release-2.16.0_)|
|SDK_VERSION|See [sdk versions](https://beam.apache.org/documentation/runtime/environments/#buidling-container-images) (e.g _py37_)|
|FLINK_VERSION|See [flink versions](https://beam.apache.org/documentation/runners/flink/) (e.g _1.8_)|
|GCR_HOSTNAME|See [hostnames](https://cloud.google.com/container-registry/docs/pushing-and-pulling) (e.g _asia.gcr.io_)|
|PROJECT_ID|Your google cloud platform _project id_|

## On build server
### 1. Clone beam repository

```
git clone https://github.com/apache/beam.git -b ${BEAM_RELEASE}
cd beam
```

### 2. Build harness container

https://beam.apache.org/documentation/runtime/environments/#buidling-container-images

```
./gradlew :sdks:python:container:${SDK_VERSION}:dockerPush -Pdocker-repository-root=${GCR_HOSTNAME}/${PROJECT_ID} -Pdocker-tag=${BEAM_RELEASE}
```

### 3. Build job server

```
./gradlew :runners:flink:${FLINK_VERSION}:job-server-container:dockerPush -Pdocker-repository-root=${GCR_HOSTNAME}/${PROJECT_ID} -Pdocker-tag=${BEAM_RELEASE}
```

### 4. Confirm image

```
for r in `gcloud container images list --repository=${GCR_HOSTNAME}/${PROJECT_ID} | grep -v NAME`; do echo $r; gcloud container images list-tags ${r}; echo ""; done
```

## On target server

### 1. Clone dev environment

```
git clone https://github.com/yuwtennis/beam-deployment.git
```

### 2. Start docker compose

```
cd beam-deployment/flink-session-cluster/docker
docker compose up
```