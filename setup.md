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

Once the images are installed you should be able to SSH into the Pi. Make sure your configuring PC, Rasberry Pi and the printer are in same network.

`ssh pi@printhen.local`

the password for it is **raspberry**

##Setting up printhen

from your PC, go to [http://printhen.local:8001](http://printhen.local:8001)
Once you go there setup the following details

* username - The username of the email Id that is going to serve the printing needs. (use username@domainname.com notation)
* password - The password

* IMAP hostname - your IMAP hostname for reading mails(eg. imap.gmail.com)
* SMTP hostname - your SMTP hostname for sending mails(eg. smtp.gmail.com)

```diff
- Note : if you are using gmail account as your serving account then you need to enable IMAP.
```
 Check [here](https://support.google.com/mail/answer/7126229?visit_id=1-636186922207140473-4045883180&rd=1) to know how to enable IMAP.

```diff
- Note : Also to enable IMAP access via code, you need to enable "Less secured app access" 
```
check [here](https://support.google.com/accounts/answer/6010255) to know how to enable "Less secured app access"


Thats it!

your printHen installation is ready to serve! test by sending a test mail.  


##Troubleshooting

If you have trouble installing printhen kindly do the following

* Check the integrity of the image by checking the MD5 checksum
* Check if Gunicorn and celeryd are running. 
    SSH into pi 
   `ssh pi@printhen.local`
    Just give
   ` restart-printhen`

* try to check the celery logs if there is any exception.
  SSH into pi
  `ssh pi@printhen.local`
   just give
   `show_celery_log`

* If nothing works, raise an issue in [issue tracker](https://github.com/Print-Hen/print-hen/issues) or mail to raghuram8892@gmail.com