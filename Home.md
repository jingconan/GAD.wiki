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



