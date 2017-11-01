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

# Modules in the Taito-GPU
Various software has been prepared by the server and well packed so that you can use them easily.
e.g. 

`module avail`
Then you will see available packages, like
![](https://github.com/HenglinShi/CaffeInstallationScript/blob/master/moduleAvail.png)


## Using Graphical Interface with X11


## Using caffe 1
The CSC taito-GPU server has already provided 

module purge
module avail
module avail <Module Name> ##e.g. module avail caffe
module load caffe


This caffe was built with OpenCV 2.4.10 and Python 3.4.5. If you want build your own caffe based on Python 2.7


module purge
module load python-env/2.7.10
python -V
# Down load your own caffe and place it in the right place


## How to use Nsight on Taito-GPU
Requirements: Putty, Xming
## Configure Xming and starting Xming Server


## Configure X11 forwarding for Putty
srun -n 1 -N 1 --gres=gpu:k80:1 --x11=first -p gpu nsight
