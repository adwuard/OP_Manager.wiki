## SD Card
First we need to prepare a boot image for the raspberry pi w zero's boot micro SD card.
I recommend an 16GB+ at least U1 speed SD card for this project. The image itself typically takes up to 4G. The rest will be the storage for you projects and patches.

### Create bootable image
For this project I used Comitup linux distribution.    
Link: https://davesteele.github.io/comitup/  
It's a nice environment that supports Wifi broadcasting. We need this because we can not access content on boot SD by just plugging into the computer. This wifi broadcasting enables us to access files on the OP-1 Manager on the go by just connecting to it's WIFI hotspot.

Installing bootable image are quite easy with [Etcher](https://www.balena.io/etcher/). So, I am not including it’s installation steps here.  
 
## Monitor-less SSH Setup
Once the image is installed on to the SD card go ahead plug it into the SD card slot on raspberry pi. And power it up. After it's fully booted. Connect to its wifi hotspot. Then you can access the system with SSH.  

Check for the Raspberry pi's IP address for SSH access.  
`ssh pi@xxx.xxx.xxx`  



## Setup I2C 
I2C tools for the display   
`sudo apt-get install -y python-smbus`    
`sudo apt-get install -y i2c-tools`  
`sudo pip3 install adafruit-circuitpython-ssd1306`  

### Enable i2c interface on raspberry pi  
`sudo raspi-config`  
`sudo reboot`  

`git clone https://github.com/adafruit/Adafruit_CircuitPython_SSD1306.git`  
`cd`  
`python setup.py install`  


`sudo pip install Adafruit_GPIO`  
`sudo pip install pyusb`  
`sudo pip install psutil`  
`sudo pip install smbus2`  


