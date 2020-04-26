1. Installed realvnc on my mac: https://www.realvnc.com/en/connect/download/viewer/macos/
2. Installed vnc server on Ec2(ubuntu) using: https://hackernoon.com/installation-of-vnc-server-on-ubuntu-1cf035370bd3
     Providing instructions just in case the link is changed or not working.
# ```     1. $ sudo apt-get install --no-install-recommends ubuntu-desktop gnome-panel gnome-settings-daemon metacity nautilus gnome-terminal gnome-core```
#      ```2. $ sudo apt-get install vnc4server```
#      ```3. $ sudo cp /usr/bin/vncserver /usr/bin/vncserver.bkp```
#      ```4. $ sudo vim /usr/bin/vncserver```
#      ```5. #Find this line "# exec /etc/X11/xinit/xinitrcnn".```
# ````#and add these lines like below````
#     ````"# exec /etc/X11/xinit/xinitrcnn".````
#        ````"gnome-panel &n".````
#        ````"gnome-settings-daemon &n".````
#        ````"metacity &n".````
#        ````"nautilus &n".````
#        ````"gnome-terminal &n".````
      






