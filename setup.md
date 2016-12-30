#Setup

Setting up printHen is easy. All you need is to flash the printHen image to your Raspberry Pi and fill in some details in the settings and thats it. In the next section we will see step by step how to do this.


##Flashing the Pi

###Requirements
* Raspberry Pi
* A Micro SD memory card( 16GB or more recommmended)
* A PC or Mac
* A card Reader


First, download the PrintHen image from here. Make sure to check the MD5 checksum to check the integrity of the image. Once downloaded, insert the memory card in a card reader and insert it to your PC or Mac.

Please check the Raspberry Pi documentation for installing the images.
* [Mac ](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md)
* [Linux ](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md) 
* [Windows ](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md)

Once the images are installed you should be able to SSH into the Pi.
for Raspberry Pi 3 you can simply do
`ssh pi@raspberrypi.local`

for Raspberry Pi 2 you need to log into your router and find out the IP