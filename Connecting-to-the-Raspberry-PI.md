## Prerequisites
- Install [MobaXterm Home Edition](https://mobaxterm.mobatek.net/download.html).

## Setup
- Plug in the Raspberry Pi.
- Launch MobaXterm.

## Connecting via SSH
- In MobaXterm, click __Start a new remote session__.
- Select __SSH__.
- Under __Remote host__, type `192.168.0.222`.
- Check __Specify username__ and type `capstone`.
- Click __OK__.
- When the terminal prompts you for the password, type `Capstone123!`.

## Connecting via VNC
- In MobaXterm, click __Start a new remote session__.
- Select __VNC__.

### If the Raspberry Pi is connected to a monitor
- Under __Remote hostname or IP address__, type `192.168.0.222:0`.
- When the window prompts you for the password, type `Capstone123!`.

### If the Raspberry Pi is not connected to a monitor
- Under __Remote hostname or IP address__, type `192.168.0.222:1`.
- When the window prompts you for the password, type `Capstone123!`.