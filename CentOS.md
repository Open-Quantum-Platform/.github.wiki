The CentOS and its variants requires special attention to the installation of prerequisites.

1. Updating and Upgrading CentOS.
```bash
sudo dnf config-manager --set-enabled crb
sudo dnf -y install epel-release epel-next-release
```
2. Installations by dnf.
```bash
sudo dnf -y install git python3 pip python-devel gfortran g++ openblas-devel vim lapack-devel meson libomp 
```
3. Installations by pip. 
```bash
sudo pip install scipy ninja cffi cmake dftd4
```
4. Setting Intel Math Library, if you have installed it.
```bash
source ~/intel/oneapi/setvars.sh
```

[Going back to Installation](Installation)