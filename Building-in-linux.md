install libfontconfig1-dev first

## spyder could not load LD_LIBRARY_PATH

### solution

Add the library path

`/usr/local/cuda-8.0/lib64/

/usr/local/cuda-8.0/nvvm/lib64/`

to "/etc/ld.so.conf", and then updating it via "sudo ldconfig". 

ref: https://groups.google.com/forum/#!topic/spyderlib/zUPW9O-wViM

## anaconda could not run arrayfire

shows "libstdc++.so.6: version `CXXABI_1.3.8' not found". 

Add "/usr/lib/" to "/etc/ld.so.conf", then updating it via "sudo ldconfig". 