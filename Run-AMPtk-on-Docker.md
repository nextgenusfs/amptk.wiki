There is a base installation of AMPtk on Docker at nextgenusfs/amptk-base. Because usearch9 is required but must be personally licensed, here are the directions to get a working AMPtk docker image.

1) Download the Dockerfile build file.
```
wget https://raw.githubusercontent.com/nextgenusfs/amptk/master/Dockerfile
```
2) Download usearch9.2.64 for linux (32 bit version) [here](http://www.drive5.com/usearch/download.html)

3) Build AMPtk docker image
```
docker build -t amptk -f Dockerfile .
```
4) You can now launch the docker image like so (make sure files you need are in current directory)
```
docker run -it --rm -v $PWD:/work amptk /bin/bash
```
