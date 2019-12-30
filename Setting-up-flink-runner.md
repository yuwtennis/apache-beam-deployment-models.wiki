# Prerequisite

1. Prepare Environment

https://github.com/apache/beam#getting-started

```
sudo apt-get install \
    openjdk-8-jdk \
    python-setuptools \
    python-pip \
    virtualenv
```

2. Login to remote container registry

https://cloud.google.com/container-registry/docs/advanced-authentication

# INSTRUCTION

### NOTICE This instruction assumes your using GCR as container registry

1. Clone beam repository

```
git clone https://github.com/apache/beam.git
cd beam
```

2. Build harness container

https://beam.apache.org/documentation/runtime/environments/#buidling-container-images

```
e.g
./gradlew :sdks:python:container:py37:docker
```

3. Build job server

```
e.g
./gradlew :runners:flink:1.9:job-server-container:docker
```

4. tag sdk image

```
e.g
docker tag apachebeam/flink1.9_job_server ${GCR_HOSTNAME}/${PROJECT_ID}/IMAGE
```

5. tag job server
```
e.g
docker tag apachebeam/flink1.9_job_server ${GCR_HOSTNAME}/${PROJECT_ID}/IMAGE
```