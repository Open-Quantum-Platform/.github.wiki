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

[Going back to Installation](Installation)