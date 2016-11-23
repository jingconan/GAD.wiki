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


## About Configuration File

There are two versions of configuration. 

# Version 0
If not explicitly specified, configuration file is version 0

This version was designed to handle only two types of features
1. Numerical Values.
2. IP Address. It can only handle IPs in one column and the column name must be 'src_ip'.  When loading data, it will delete the 'src_ip' column and instead two columns 'cluster' and 'dist_to_center' instead.

Example: https://github.com/hbhzwj/GAD/blob/master/example-configs/detect-config.py

DETECTOR_DESC a dictionary for detection configuration. In particular, DETECTOR_DESC.fea_option is a dictionary that specifies the quantization schema.

Since version 0 was designed only for a specific usage, we encourage you to use version 1 if possible.

# Version 1
Version 1 is introduced to support more complex features. You can add the following line
```
VERSION = 1
```

to you configuration file to tell the program that the configuration file is version 1.
Here is example of version 1 config: 
https://github.com/hbhzwj/GAD/blob/master/example-configs/detect-config-botnet.py


 categorical, numerical, ipv4_address, port





