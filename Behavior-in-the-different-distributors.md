# Sudo

Distros based on "RPI OS" use passwordless `sudo`. Ubuntu does not, for example.
This means that commands cannot be carried out without password legitimation. The goal of Pigro is mostly without a dermal. So that Pigro on Ubuntu works exactly as well as on RPI OS, the commands with `pkexec` are carried out. This calls a graphic password dialog.

**Example:**

`# Get Distro    `    
`distro_get = distro.id()    `    
`print("Your Distro is: " + distro_get)  `      
    
`global legit    `    
`legit = "sudo"    `    
    
`if distro_get == "ubuntu":    `    
    `legit = "pkexec"    `     
`else:    `     
    `legit = "sudo"    `     
     
`def reboot_n():    `     
    `popen(f"{legit} reboot")    `     


# Tabs
I removed the Look & Camera Tab in the Ubuntu version. Why? Because Ubuntu is not intended to change the desktop environment profoundly. I recommend not to remove or replace any `Wayland` `GDM` or `Gnome`. This only leads to errors. A link to `Gnome Extensions` is tab.
