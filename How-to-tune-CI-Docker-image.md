The CI runs in Docker images which are stored on the [project's GitLab registry](https://qchemlab.knu.ac.kr/open-quantum-package/modules/container_registry).
Sometimes, new pre-installed software should be made available to build and run OQP, like BLAS/LAPACK, MPI, compiler suites etc. To do this one needs to modify the docker image at the registry.

## Docker file for CI
The new image can configured by making/editing a Dockerfile. It contains several docker commands which are run one by one during image preparation step. Here is an example of such file which is used at Aug 2024:

```Dockerfile
FROM ubuntu:20.04

ARG DEBIAN_FRONTEND=noninteractive
ENV TZ=Etc/UTC
RUN apt update \
   && apt install -y build-essential gcc gfortran g++ \
                     python3-dev python3-pip \
                     libopenmpi-dev \
                     libopenblas-dev libopenblas64-dev \
   && apt clean

RUN pip3 --no-cache-dir install cmake ninja cffi black numpy scipy


CMD ["/bin/bash"]
```

The command `FROM` selects the base image which is a public Ubuntu 20.04 image from docker.hub. You can use another version of the Ubuntu by checking available options here: [https://hub.docker.com/_/ubuntu](https://hub.docker.com/_/ubuntu).

`ARG` and `ENV` commands are used to set up environment variables during image build and buld+run steps respectively.

`RUN` command runs shell command inside the container during image build step. Here, for example `RUN` commands are used to install Ubuntu packages using apt package manager and python packages with pip.

The command `CMD` sets the 'entry point for the image', i.e. the command which will be executed during 'docker run'. The example image starts Bash shell.

Many of Docker commands can be repeated multiple times and will be applied in their respective order. Note, however, that each command creates an additional layer in Docker image, so their repetition should be done wisely. For details and other commands syntax refer to the Docker manual.

## Creating/updating the image
The image which is used in CI is tagged `qchemlab.knu.ac.kr:5050/open-quantum-package/modules/ci-ubuntu:latest`
To do this one needs to follow the steps:
- Install docker to your computer if it is not installed
- Create a new empty folder and switch to it in your shell
- Put in a folder a single file named `Dockerfile`, which contains relevant commands
- Log in to the registry (should be done only once): `docker login qchemlab.knu.ac.kr:5050`. You need to use website credentials here
- Optionally, you can update the existing Ubuntu image on your computer by running `docker pull <image>`, where `<image>` can be e.g. `ubuntu:20.04`
- Run\
  `docker build -t qchemlab.knu.ac.kr:5050/open-quantum-package/modules/ci-ubuntu:<version> .`\
  Note the dot at the end of the command which denotes the current folder (which contains Dockerfile). `<version>` can be anything, I personally use the `year.month` format, e.g. `2024.8`
- Next, if everything works as expected, you can add `latest` tag to your image. The syntax of the tagging command is\
  `docker tag old_tag new_tag`\
   It can become a long line:\
  `docker tag qchemlab.knu.ac.kr:5050/open-quantum-package/modules/ci-ubuntu:<version> qchemlab.knu.ac.kr:5050/open-quantum-package/modules/ci-ubuntu:latest`\
  Alternatively, you can use an image id instead of the `old_tag`. You can find it in the output of `docker image ls` command.
- Push you image to the registry:\
  `docker push qchemlab.knu.ac.kr:5050/open-quantum-package/modules/ci-ubuntu:<version>`\
  Now (optionally) you can start testing your image by setting your version in the first line of `.gitlab-ci.yml` in your branch.\
- If you feel that everything is good, you can push the tag `latest` to the registry:\
  `docker push qchemlab.knu.ac.kr:5050/open-quantum-package/modules/ci-ubuntu:latest`\
  Now it will be used as default in all branches during the CI. Don't forget to roll back changes in the `.gitlab-ci.yml` in your branch if you edit it.