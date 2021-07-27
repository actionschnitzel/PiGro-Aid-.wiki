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