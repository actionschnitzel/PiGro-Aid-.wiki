
One app to control them all. Just kidding ...

PiGro is a python GUI written with tkinter. Each button is linked to a "sudo apt" command or a script.

My idea is not revolutionary, but unfortunately there is no control panel that combines all the options of the Pi. So I just wrote one to myself

### How it worx
```
def contxt_button():
    popen("sudo xdg-open /boot/config.txt") #tells button what to do


Button=Button(text"neno config.txt, command=contxt_button).pack() #Button with Label on it 
```
    
So.... no magic here