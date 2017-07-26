As listed in the KernelHive README, the following prerequisities are required:

* Nvidia proprietary drivers
* nvidia-opencl-dev
* boost (system, filesystem, thread)
* mongodb (2.6.x)
* mongo-cxx-driver (26compat)
* libssl-dev
* g++
* cmake
* jdk (version 7)
* maven
* glassfish 3.1.2.2

## Installing nVidia propietary drivers

It is necessary to install nVidia proprietary drivers to use Kernel Hive.

Before installation, if you're currently running _Nouveau_ drivers, please follow [this guide on how to remove them](http://www.allaboutlinux.eu/remove-nouveau-and-install-nvidia-driver-in-ubuntu-15-04/) (unfortunately, it is necessary to do so). 

Proprietary drivers can be installed by downloading and running downloaded executable as root:
  
    wget http://us.download.nvidia.com/XFree86/Linux-x86_64/375.26/NVIDIA-Linux-x86_64-375.26.run
    sudo sh NVIDIA-Linux-x86_64-375.26.run

or using repositorial version of drivers:

    sudo add-apt-repository ppa:graphics-drivers/ppa
    sudo apt-get update
    sudo apt-get install nvidia-375 nvidia-prime
    sudo reboot

When using Secure Boot, remember to disable it while rebooting (with password set during the driver installation).

## Installing Intel CPU OpenCL support (Ubuntu)

[Original post](https://askubuntu.com/questions/850281/opencl-on-ubuntu-16-04-intel-sandy-bridge-cpu)

Download this file [OpenCL™ Runtime 16.1.1 for Intel® Core™ and Intel® Xeon® Processors for Ubuntu* (64-bit)](https://software.intel.com/en-us/articles/opencl-drivers#latest_linux_SDK_release) ([mirror](https://nofile.io/f/KYQ8Y8azRQY/opencl_runtime_16.1.1_x64_ubuntu_6.4.0.25.tgz)).

Install packages for converting RPM packages to DEB packages:

    sudo apt-get install -y rpm alien libnuma1

Unpack downloaded file and enter `rpm` directory:

    tar -xvf opencl_runtime_16.1.1_x64_ubuntu_6.4.0.25.tgz
    cd opencl_runtime_16.1.1_x64_ubuntu_6.4.0.25/rpm/

Convert RPM files to DEB packages:

    fakeroot alien --to-deb opencl-1.2-base-6.4.0.25-1.x86_64.rpm
    fakeroot alien --to-deb opencl-1.2-intel-cpu-6.4.0.25-1.x86_64.rpm

Install .deb packages:

    sudo dpkg -i opencl-1.2-base_6.4.0.25-2_amd64.deb
    sudo dpkg -i opencl-1.2-intel-cpu_6.4.0.25-2_amd64.deb

Open new file in this path:

    sudo vim /etc/ld.so.conf.d/intelOpenCL.conf

and add the line:

    /opt/intel/opencl-1.2-6.4.0.25/lib64/clinfo

Create a vendors dir and add intel.icd:

    sudo mkdir -p /etc/OpenCL/vendors
    sudo ln /opt/intel/opencl-1.2-6.4.0.25/etc/intel64.icd /etc/OpenCL/vendors/intel64.icd
    sudo ldconfig

test if this worked by using this command to list your devices:

    clinfo

It should show Intel CPU platform with OpenCL support.

To test if the driver works properly download this file:

    https://codeload.github.com/hpc12/tools/tar.gz/master

([mirror](https://nofile.io/f/poQeXtvqoa4/tools-master.tar.gz))

Run this code to make sure everything works:

    tar xzvf tools-master.tar.gz 
    cd tools-master
    make
    ./print-devices

It should print out list of OpenCL-supporting devices. Also, running this command and selecting Intel device should check if execution of OCL kernels is correct:

    ./cl-demo 1000 10

This demo program should print out parameters of the device and `GOOD` if there is OCL support on your CPU.


## Installing basic requirements

For sake of compatibility and eliminating lots of runtime errors, it is recommended to use Java 8 JRE and JDK to run KH. Also, Glassfish 3.1.2.2 is not compatible with that Java version - instead, install Glassfish 4.1.1.

Script for satisfying these requirements (for Ubuntu 16.04 LTS):


    #!/bin/bash
    # Install Kernel Hive dependencies
    
    sudo apt-get install python-software-properties
    sudo add-apt-repository ppa:webupd8team/java
    sudo apt-get update
    sudo apt install gcc g++ build-essential scons subversion nvidia-cuda-toolkit nvidia-opencl-dev nvidia-opencl-icd-375 libboost-all-dev libssl-dev oracle-java8-installer maven cmake mongodb-clients
    wget https://github.com/mongodb/mongo-cxx-driver/archive/legacy-0.0-26compat-2.6.12.tar.gz
    tar xfz legacy-0.0-26compat-2.6.12.tar.gz 
    cd mongo-cxx-driver-legacy-0.0-26compat-2.6.12/
    scons --prefix=$HOME/mongo-client-install install-mongoclient --use-system-boost --full --disable-warnings-as-errors
    cd ..
    sudo cp $HOME/mongo-client-install/lib/libmongoclient.a /usr/lib
    sudo cp -R $HOME/mongo-client-install/include/mongo/ /usr/include/
    wget http://download.java.net/glassfish/4.1.1/release/glassfish-4.1.1.zip
    unzip glassfish-4.1.1.zip

[mirror of MongoDB driver legacy-0.0-26compat-2.6.12.tar.gz](https://nofile.io/f/GVk9GaSDHRX/legacy-0.0-26compat-2.6.12.tar.gz)

Remember to set `GLASSFISH_BIN_PATH` to `.../glassfish4/bin` instead of `.../glassfish3/bin`.

Besides that, please follow point **0.** of [KH User's manual](https://kask.eti.pg.gda.pl/redmine/projects/kernelhive/wiki/Developers_Guide), to enable graph image files serving by GlassFish.

Some of these packages open their external installers, follow them with default settings.

**Be aware that the script above copies `$HOME/mongo-client-install/include/mongo` to `/usr/include/mongo` and  `$HOME/mongo-client-install/lib/libmongoclient.a` to `/usr/lib/libmongoclient.a`.**

## MongoDB database

Besides _mongodb_ drivers (_26compat_), Kernel Hive uses also MongoDB database. It can be installed simply with Docker ([How to install Docker on Ubuntu](https://docs.docker.com/engine/installation/linux/ubuntulinux/)):

    docker run -it -p -d 27017:27017 --name mongoContainer mongo:latest

__It's noticeable to run it from account that is a member of `docker` usergroup. One can obtain a proper group by executing command `sudo usermod -aG docker`__.

Even if after joining your user account to `docker` group, it is still not possible to run docker container (error `docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.`), execute command, which makes this account an owner of `docker.sock` file:

    sudo chown $USER:docker /var/run/docker.sock

To make it run every system load, it is recommended to use `supervisor` program. Install it with:

    sudo apt install supervisor

And prepare new file `/etc/supervisor/conf.d/mongo_docker.conf` containing:

    [program:mongo_docker]
    command=docker start mongoContainer
    autostart=true
    autorestart=false
    stderr_logfile=/var/log/mongo_docker.err.log
    stdout_logfile=/var/log/mongo_docker.out.log

Next, invoke these commands to launch supervisor and load that config:

    sudo service supervisor start
    sudo supervisorctl reload

It will cause our dockerized MongoDB container to be run everytime system launches. Also it will store its logs in files given above.

Note that in MongoDB versions higher than 3.0 the authorization method has changed. The default one is now __SCRAM-SHA-1__, instead of previous __MONGODB-CR__. Before adding user "hive-dataserver" (according to KH manual), it is needed to change authorization method to the previous one. You may connect to DB with shell program and invoke these commands:

    use admin
    db.system.users.remove({})
    db.system.version.remove({})
    db.system.version.insert({ "_id" : "authSchema", "currentVersion" : 3 })

The other possibility of compatibility with KH is to pull Docker image of some older version of MongoDB (project is using version 2.6 by default).

**If you plan to use HPCPM with KernelHive, note that, due to not using authentication to MongoDB, HPCPM will have to use separate instance of database to work.**

Remember to follow the [KH MongoDB configuration](https://kask.eti.pg.gda.pl/redmine/projects/kernelhive/wiki/Configuring_MongoDB_as_dataserver_provider).

## OpenCV not found issue

If KHBuilder shows you an error stating, that OpenCV is unavailable in your system, please follow [Install-OpenCV](https://github.com/jayrambhia/Install-OpenCV/) ([package mirror](https://nofile.io/f/YNkNWuxlQj0/Install-OpenCV-master.zip)) repository and install OpenCV with automated script for Ubuntu.

## OpenCL platforms count equals 0 issue

If you are experiencing issues with KH not finding your OpenCL device (nVidia GPU), even with drivers properly installed, follow [this guide to nvidia-opencl reinstallation](https://docs.google.com/document/d/115luTkS4SvyR3dzLJJojMp-Y9oFy_iOHVQcfh_2SQrw).