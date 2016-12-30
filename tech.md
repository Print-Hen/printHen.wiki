# Technical Specifications

This page discusses about the technical aspects of printHen. If you are not a contributing developer or not a techie just trying to hack into printHen, this is not a page for you. If you just want to setup printHen, please refer [Setting up PrintHen](setup)

##Architecture


<ARCHITECTURE DIAGRAM COMING SOON>

Basically, printHen consists of three main components

* The Main App
* Tasks
* NLP module

## The Main App
"The Main App" which is a Django app runs the "Celery" tasks within itself. The celery task runs every 10 second checking for new mail from the configured mailID. If there is a mail, it sends the body to `printhen_wit.py` and it uses the Wit API to parse the content and sends a Dict with values back. Those values are then passed back to [Pycups](https://pypi.python.org/pypi/pycups) and sent to the printer for printing.

##Tasks
Other than the main `CheckForMail()` task, which runs every 10 seconds, there are other tasks for the printer maintenance and other reporting stuffs. If you want to add any feature to printHen, Tasks are where you will be concentrating on.

#NLP module
PrintHen uses [Wit.ai](wit.ai) for its NLP needs. The single file `printhen_wit.py` is all you need for doing the NLP work. We have a dedicated Wit.ai app which is developed and trained for NL Processing. You can either use the default wit.ai app and use printHen or use your own wit.ai app to explore. If you are testing and hacking around kindly change the access token in `printhen_wit.py`. 

**Note: This is a production level trained app and it took us hours to train this for proper execution. Since the code is open there is no way to hide this token. So kindly don't misuse it.** 



##Design decisions
**Note: This section is written by the original author `Raghuram Iyer "Ragzzy-R"`. Kindly don't edit it.**


There are quite a few design decisions made beforehand for various reasons. In this section, I'll justify those decisions

* Firstly, the main app is written in Django. The only reason for it is that the initial devs are comfortable with it. In future if the contributors wanted to port to a different framework, there is always room for it.

* Wit.ai is chosen because, well... its easy and cool. When the development started, we decided to use [NLTK](http://www.nltk.org/) and kind of almost made a working system. Still, there were lots of drawbacks in that system. If you notice the source code,  `printhen_nltk.py` is still there. Well, its no more used but it is not deleted from the master branch because, its hours of research and reading manuals. So I kind of have feelings for that code 👅 .  

* The reason Raspberry Pi is chosen is obvious. "Cost cutting". 

   > Never use a computer for doing a Pi's job 

 one thing needed to be considered is how thick the Pi can be? We run [Gunicorn](http://gunicorn.org/) in the pi for serving setup pages. We use OpenOffice packages to help [unoconv](https://linux.die.net/man/1/unoconv) to convert the docs to pdf in order to print. These are extra burden for Pi. But we didn't have an option. If anyone has an alternatives for this kindly raise an issue.


* The multiple page ranges is something that's been bothering me ever since I started working on this project. Well in Pycups if you want to give multiple page ranges, you just give options as  3-4,7-10,12,15 etc. thats quite easy. But that is not as easy as it sounds to parse that much of an ambiguous sentence in NLP. People speak crazily. There could be a million ways to say `print me from page 3 to 4 and 7 to 10 and also page 12 and 15`. I really couldn't think of a way to create templates for it and train it. To all the future contributors, if you could find a way to do it, kindly raise an issue.



