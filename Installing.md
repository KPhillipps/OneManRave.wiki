

***
I didn't get balena to work.  Still testing this next section.
___________

Install balena CLI in order to build the Tinker image

https://github.com/balena-io/balena-cli/blob/master/INSTALL.md#standalone-zip-package

edit the image on the google drive to add a network

change to the google drive SeeSound directory
run the command 
sudo balena local configure ./balena-cloud-asus-tinker-board-s-2.38.3+rev1-dev-v9.15.7.img
follow the prompts to set the network ssid and password

run balenaEtcher to build an image on theSD card 
or use the website to register the device
https://dashboard.balena-cloud.com/apps/1700104/devices

______________________
using this guide:
https://blog.alexellis.io/first-impressions-asus-tinkerboard/

add docker

add kubernetes




#### Install python 3.8.2

use pyenv to install python
https://installvirtual.com/how-to-install-python-3-8-0-on-debian/


``` linux
sudo apt install python3
```

#### Install pip

``` linux
sudo apt install python3-pip
```


#### Prerequisites
-------------

To install the ``madmom`` package, you must have either Python 2.7 or Python 3.5 or newer and the following packages installed:

- `pip3 install numpy`
- `pip3 install scipy `
- `pip3 install cython`
- `pip3 install mido `
- `pip3 install pytest `
- `sudo apt-get install python3-pyaudio`
- `pip3 install pyfftw`


#### Install Madmon from source
-------------

`git clone --recursive https://github.com/CPJKU/madmom.git`


#### Install Aubio
-------------

`pip3 install aubio`


#### Audio visualization
-------------
```
pip install pyqtgraph
pip3 install --user pyqt5  
sudo apt-get install python3-pyqt5  
sudo apt-get install pyqt5-dev-tools
sudo apt-get install qttools5-dev-tools
```

#### Install pySerial
----

`pip3 install pyserial` 