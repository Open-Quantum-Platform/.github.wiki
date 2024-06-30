The Ubuntu requires special attention to the installation of prerequisites.

1. Updating and Upgrading Ubuntu.
```bash
sudo add-apt-repository universe
sudo add-apt-repository main
sudo apt-get update -y
```
2. Installations by apt.
```bash
sudo apt-get install -y ninja-build liblapack-dev
sudo apt -y install python3-pip 
sudo apt -y install python3-cffi git gfortran g++ pkg-config libhdf5-dev libblis-dev liblapack-dev libopenblas-base
```
3. Installations by pip and snap. Snap is needed to install recent version of cmake.
```bash
sudo pip install meson dftd4
sudo snap install cmake 
sudo ln -s /snap/bin/cmake /usr/bin/cmake
```
3. Setting the PATH for cmake in .bashrc in the case of version 3.27.6.
```bash
export PATH=~/cmake-3.27.6-linux-x86_64/bin:$PATH
```

4. Setting Intel Math Library, if you have installed it.
```bash
source ~/intel/oneapi/setvars.sh
```

[Going back to Installation](Installation)