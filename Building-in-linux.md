install libfontconfig1-dev first

## spyder could not load LD_LIBRARY_PATH

### solution

Add the library path

`/usr/local/cuda-8.0/lib64/`

`/usr/local/cuda-8.0/nvvm/lib64/`

to "/etc/ld.so.conf", and then updating it via "sudo ldconfig". 

ref: https://groups.google.com/forum/#!topic/spyderlib/zUPW9O-wViM

## anaconda could not run arrayfire

shows "libstdc++.so.6: version `CXXABI_1.3.8' not found". 

Add "/usr/lib/" to "/etc/ld.so.conf", then updating it via "sudo ldconfig". 


## change gcc to gcc5

sudo apt-get install gcc-5 g++-5


`export CC=/usr/bin/gcc-5`

`export CXX=/usr/bin/g++-5`

`cmake /path/to/your/project`

`make`



Here's a complete example of jHackTheRipper's answer for the TL;DR crowd. :-) In this case, I wanted to run g++-4.5 on an Ubuntu system that defaults to 4.6. As root:

    apt-get install g++-4.5
    update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.6 100
    update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.5 50
    update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.6 100
    update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.5 50
    update-alternatives --install /usr/bin/cpp cpp-bin /usr/bin/cpp-4.6 100
    update-alternatives --install /usr/bin/cpp cpp-bin /usr/bin/cpp-4.5 50
    update-alternatives --set g++ /usr/bin/g++-4.5
    update-alternatives --set gcc /usr/bin/gcc-4.5
    update-alternatives --set cpp-bin /usr/bin/cpp-4.5
Here, 4.6 is still the default (aka "auto mode"), but I explicitly switch to 4.5 temporarily (manual mode). To go back to 4.6:

    update-alternatives --auto g++
    update-alternatives --auto gcc
    update-alternatives --auto cpp-bin
(Note the use of cpp-bin instead of just cpp. Ubuntu already has a cpp alternative with a master link of /lib/cpp. Renaming that link would remove the /lib/cpp link, which could break scripts.)





87
down vote
accepted
Step 0: Install cuda from the standard repositories. (See How can I install CUDA on Ubuntu 16.04?)

Step 1: Register an nvidia developer account and download cudnn here (about 80 MB)

Step 2: Check where your cuda installation is. For the installation from the repository it is /usr/lib/... and /usr/include. Otherwise, it will be /usr/local/cuda/ or /usr/local/cuda-<version>. You can check it with which nvcc or ldconfig -p | grep cuda

Step 3: Copy the files:

    $ cd folder/extracted/contents
    $ sudo cp -P include/cudnn.h /usr/include
    $ sudo cp -P lib64/libcudnn* /usr/lib/x86_64-linux-gnu/
    $ sudo chmod a+r /usr/lib/x86_64-linux-gnu/libcudnn*