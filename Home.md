Welcome to the GAD wiki!


# FAQ

## Got error message fatal error: 'numpy/arrayobject.h' file not found

You may come across this error message when trying to run
./cmdgad detect -c ./example-configs/detect-config.py -d ./test/n0_flow.txt --method='mfmb' --pic_show

Some versions of GAD uses cython to compile some performance critical modules. 
This error message indicates that cython had hard time to find the header files 


Solution:

https://github.com/andersbll/cudarray/issues/25

you can create a symlink like (from within /usr/local/include):

    cd /usr/local/include
    ln -s /usr/local/lib/python2.7/site-packages/numpy/core/include/numpy numpy


## About Configuration

There are two versions of configuration. 

# Version 0
By default it is version 0

Verison 0 only support numerical value and .
Example: https://github.com/hbhzwj/GAD/blob/master/example-configs/detect-config.py



# Version 1
Version 1 is introduced to support more complex features. You need to add

```
VERSION = 1
```

to you configuration file to indicate it is version 1.
Here is example of version 1 config: 
https://github.com/hbhzwj/GAD/blob/master/example-configs/detect-config-botnet.py


 categorical, numerical, ipv4_address, port





