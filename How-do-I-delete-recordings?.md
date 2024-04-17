Currently there is a bug in Web UI not allowing you to delete recordings.

I thought I would put together a list of commands here that can be used to manually delete recordings using a Linux terminal.

- In Linux if you use the ctrl + alt + t shortcut you should be able to launch a terminal window
- Once you have your terminal window navigate to the folder containing the recordings (most likely) ```cd ~/bobinstall/assets/recordings``` 
- **Note:** If you were a beta tester its more likely to be located here ```cd ~/bobcamera/assets/recordings``` 
- You should now be in the recordings folder.
- Type ```ls``` to get a directory listing 
- Determine which date/folder you want to delete and run the following command where 20240417 is the name of the folder I want to delete ```sudo rm -r 20240417```
- At the prompt enter your accounts password

Folder 20240417 should now have been deleted.


