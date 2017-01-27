install libfontconfig1-dev first

## spyder could not load LD_LIBRARY_PATH

### solution

Add the library path to "/etc/ld.so.conf", and then updating it via "sudo ldconfig". 

ref: https://groups.google.com/forum/#!topic/spyderlib/zUPW9O-wViM