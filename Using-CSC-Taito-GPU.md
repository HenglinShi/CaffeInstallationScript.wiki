# Activating Your CSC Account
## Login to CSC services using university authentications
https://sui.csc.fi/web/guest


![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/lg1.png)
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/lg2.png)


Then input your university account and password, and login.

## Activating your account
In your dashborad

![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/adds.png)
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/adds2.png)

Click the Sign Up in the red box. After submitting your application, the "Add Service" icon will disappear. Then you are able to login to the CSC server.

# Login to Taito-GPU server
## Using Putty
Open you putty

![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/PUTTNCONN.png)

Then click Open and give the authentication information you just signed up

## Using Graphical Interface with X11



# Modules in the Taito-GPU
Various software has been prepared by the server and well packed so that you can use them easily.
e.g. 

```shell
module avail #list available packages on the server
module avail <Module Name> #list special packages on the server, e.g. module avail caffe

module load <Module Name> # Load a package, e.g.
module load caffe
```

For example, if you put 
```shell
module  avail
```
in the terminal, you will get
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/moduleAvail.png)

You can see caffe has already been installed.

If you want to clean packages have been loaded, you can use

```shell
module purge #Clean all loaded package
```

if you want to load a specific package, you can use 

```shell
module load caffe
```

```shell
which caffe #to check the caffe you have loaded.
```

This caffe was built with OpenCV 2.4.10 and Python 3.4.5. But you can build your own caffe if you want to use Python 2.7. We will talk about this later.

# Build your own caffe based on Python 2.7
Load python environment

```shell
module load python-env/2.7.10
```

Check right python has been loaded

```shell
python -V
```

Down load your own caffe and place it in the right place
Modifying the Makefile.config
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/caffeMkCfg1.png)
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/caffeMkCfg2.png)

``` shell
make all -j32
make pycaffe
```


# How to use Nsight on Taito-GPU
Requirements: Putty, Xming

## Configure Xming and starting Xming Server
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/xming1.png)
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/XMING2.png)
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/XMING3.png)
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/XMING4.png)
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/XMING5.png)
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/XMING6.png)

## Configure X11 forwarding for Putty
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/PUTTYX11.png)

Then you connect the Taito-GPU server with Putty again.
Then put following command in the terminal

``` shell
srun -N 1 -n 1 --mem-per-cpu=32000 -t72:00:00 --gres=gpu:p100:1 -p gpu --x11=first /appl/opt/cuda/9.0/bin/nsight
```
Then a Nsight window will appear on your screen.

# Accessing personal folders
Please refer following link
https://research.csc.fi/taito-disk-environment


# To be continued
## Caffe2
## Tensorflow