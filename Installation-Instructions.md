# Installation
Do not forget to install ffmpeg and to add it to your PATH.
#### Windows
<p><a href="https://www.geeksforgeeks.org/how-to-install-ffmpeg-on-windows/#">https://www.geeksforgeeks.org/how-to-install-ffmpeg-on-windows/#</p>

#### Linux 
<p><a href="https://www.geeksforgeeks.org/how-to-install-ffmpeg-in-linux/">https://www.geeksforgeeks.org/how-to-install-ffmpeg-in-linux/</p>

#### Mac
<p><a href="https://www.geeksforgeeks.org/how-to-install-ffmpeg-on-windows/">https://www.geeksforgeeks.org/how-to-install-ffmpeg-on-windows/</p>


#### Install  dependencies with PIP
```
pip3 install -r "path/to/requirements.txt"
```


#### Install from the github repo
```
pip3 install git+https://github.com/mcworkaholic/scdl-mcworkaholic
```
Update:
```
pip3 install git+https://github.com/mcworkaholic/scdl-mcworkaholic --upgrade
```

### Authentication

* Find your OAuth token by visiting SoundCloud after logging in and watching any of the browsers requests to the SoundCloud API, the token will be under the `Authorization` header of any of these requests
* Place OAuth token in the [config file](https://github.com/mcworkaholic/scdl-mcworkaholic/wiki/Installation-Instruction/#config-file-locations)
* You need to have this set to be able to use the `me` option
* If you have a GO+ account it will allow you to download songs in 256 kbps AAC quality, and songs which are only available with GO+

### Config file locations
* Windows: `C:\Users\username\.config\scdl\scdl.cfg`
* Mac/Linux: `~/.config/scdl/scdl.cfg`
* If `XDG_CONFIG_HOME` is set: `$XDG_CONFIG_HOME/scdl/scdl.cfg`
