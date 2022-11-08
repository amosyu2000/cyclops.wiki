__The IP address of the Pi changes frequently. Currently it is `192.168.0.224`.

## Prerequisites
- Install [MobaXterm Home Edition](https://mobaxterm.mobatek.net/download.html).

## Setup
- Plug in the Raspberry Pi.
- Launch MobaXterm.

## Connecting via SSH
- In MobaXterm, click __Start a new remote session__.
- Select __SSH__.
- Under __Remote host__, type the IP address of the Pi.
- Check __Specify username__ and type `capstone`.
- Click __OK__.
- When the terminal prompts you for the password, type `123`.

## Connecting via VNC
- In MobaXterm, click __Start a new remote session__.
- Select __VNC__.
- Under __Remote hostname or IP address__, type the IP address of the Pi, followed by `:1`.
- When the window prompts you for the password, type `Capstone123!`.