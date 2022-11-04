If the Raspberry Pi card ever corrupts, we may have to clean install the Raspbian image. We will then have to set up the environment to restore it to how it was.

## Setting up Raspberry Pi Configuration
- With a monitor plugged in, open __Applications Menu__ > __Preferences__ > __Raspberry Pi Configuration__
- Under __System__, change __Hostname__ to `capstone`
- Change __Password__ to `Capstone123!`

## Setting up VNC
From [Pi My Life Up](https://pimylifeup.com/raspberry-pi-vnc-server/)
- In terminal, run `sudo apt install tightvncserver`
- Run `vncserver :1`
- Follow the prompts in the terminal to set up the password
- Run `sudo nano /etc/systemd/system/vncserver.service`
- In the editor, paste the following:
```
[Unit]
Description=TightVNC remote desktop server
After=network.target
 
[Service]
User=capstone
Type=forking
ExecStart=/usr/bin/vncserver :1
ExecStop=/usr/bin/vncserver -kill :1
 
[Install]
WantedBy=multi-user.target
```
- Test that it is properly set up by running `sudo systemctl start vncserver` and `sudo systemctl status vncserver`

From [Stack Exchange](https://raspberrypi.stackexchange.com/a/123689)
- Run `sudo apt remove lxplug-volumepulse`

## Setting up Git
From [GitHub Docs](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account#prerequisites)
- In terminal, run `ssh-keygen -t ed25519 -C "your_email@example.com"` to generate a new SSH key
- Run `clip < ~/.ssh/id_ed25519.pub` to copy the public SSH key to your clipboard
- Add the key to your GitHub profile under __SSH and GPG keys__

## Setting up Python
- In terminal, run `pip install --user pipenv`