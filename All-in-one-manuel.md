####
# Start    
![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/home.png)    
The "START" tab contains important information. ... Like my real NAME :-D

The most important button is "READ FIRST" when I push a new update there is also new information, e.g. work arounds for bugs that I cannot solve immediately.
****
# Updater:     

![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/update.png)    

the first frame contains the source list. This can be edited immediately. Do not worry! the changes are only adopted if you press the "SAVE SOURCE LIST" button. I installed this emergency brake on purpose so that I don't mess around and accidentally break everything.

Linux users should know the other buttons. They do exactly what it says.

The GPK button is super cool, it opens the GPK update viewer, which is AMAZINGLY preinstalled but is not displayed in the menu. Question is .. Why ??? !!!!!

The big gray box is xterm. it shows you what's going on right now.

Xterm is ancient but great for embedding in programs.
You will come across it more often.
My guiding principle is "less terminal more click!" but I think it's good and important to see what happens.
****
# System:     
![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/system.png)    
I think the buttons here are also self-explanatory.
There are a few things to watch out for.
1. if you delete vcode.list, you can no longer install vscode. which is a really cool tool. Microsoft, Amazon and Google already know everything about you ;-)
2. Gparted, Neofetch, Deskpi and the Xfce tools only work if you have installed it. I'm not installing anything behind your back here.
3. FM God Mode opens your file browser with sudo so be careful.
4. Update Kernel makes an upgrade to the latest. It can be that everything doesn't run so smoothly anymore (can be)
4. System info is unfortunately not yet in real time, but I'm working on it.
****
# Installer:    

![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/installer.png)![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/shop.png)    
 

do you know RAMBO III?

_What's that? ..._
It's blue light. .....
_What does it do? ....._
It turns blue.
    
So, here you can install programs .....    
    
The special thing here is that you only have to enter the program name    
without SUDO APT-GET INSTALL BLA BAL BLA ...    
You can do this with apt / apt-get, pi-apps and snaps.    
The "UNINSTALL" button belongs to pi-apps.    
You can uninstall programs that were installed via APT with synaptic.    
In general, the installer is designed like this:    
Without having to do a lot of tinkering and digging,     
you can quickly install a program. no extras.    
Set up quickly!    
Oh ... Snaps .... yes ... that works too ... but who needs ..... neverminde    
The shop is not really a SHOP. It's more of a collection of programs that I personally find useful.    
**** 
# Look:    

![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/Look.png)    

I love this TAB!

Why? Because I've read thousands of articles on how to change the desktop under RaspiOS. The articles and forum posts were like kilometers long.

And I  compressed the whole thing into a tab.
....
A man's praise in his own mouth stinks. :-P

I think everything is well structured and in an understandable way.

I have added a guideline especially for XFCE. (Make-Me-XFCE)

Tasksel basically does most of the work.

The suggestions are again stuff that I use. I think Twister OS does a good job when it comes to desktop themes. So I don't have to try to reinvent the wheel.

If you want to make an iOS out of vanilla raspi OS you have to handle so many dependencies ... that it is faster to install Twister.

With the Look tab, I just want to fully expand your options.
****
# Tuning:    
![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/tuning.png    )    
I have to admit, I was lazy programming. If you are using the Tuning Berrys,     you should check beforehand whether there is a space between the equals of your previous tuning settings.
    
example    
Valid: (arm_freq = over9000)    
No Valid: (arm_freq = over9000)    
    
* Note that over9000 is a DBZ reference ;-) Never overclock to 9000 ... NEVER

Zram:
This creates a compressing block device right in the computer's memory. However, zRam is only used when the main memory is full: the kernel first uses the entire available RAM, then it tries to compress parts of it into zRam. In this way, more data can be kept in memory. In practice, this means that the system does not have to move to a slower hard drive so quickly, but the price is a slightly higher processor load.

64 bit mode adds the 64 bit kernel to your system. You can see how it works on the button ;-) Important !!!!! Kernel means KERNEL not distro. You will need to run a separate apt update / upgrade. 64 bit apps can only be installed in the 64 bit container. You will also have to install a few things, e.g. you have to install cmake additionally, even if it is already installed under 32 bit. And ..... yeeeees Box64 you have to install over the 64 container.
****
# Links:    
![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/Links.png    )     
As has often been mentioned, PiGro is about things that I like. Under links you can find cool stuff that I use but cannot be installed via Pigro. So read and DIY    
    
****   
# Holy Grail    
![](https://github.com/actionschnitzel/tingsandstuff/blob/main/pigro%20neu/Holy%20Grail.png    )     
I bought the book from the guy here -> [LernLinux.tv](https://www.learnlinux.tv/books/)
and was so excited about it. I've been using Linux since I was 15 years old, but "dselect" completely passed me by.
The thing is: when I use timeshift, I still have all the trash on the HDD. dselect only downloads all saved .DEBs.
You get a fresh system with all the programs you love.
    
That's why Holy Grail