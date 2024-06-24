<p align="center">
<h1><img src="https://i.imgur.com/6KVDOgE.png" height="50%" width="50%" alt="Sunshine Game Streaming Logo"/></h1>
</p>
<p align="center">
<h1><img src="https://i.imgur.com/UwSE1bN.png" height="50%" width="50%" alt="ZeroTier Logo"/></h1>
</p>
<p valign="center">
<h1><img src="https://i.imgur.com/pkB6zEy.png" height="50%" width="50%" alt="GCN Vector (Delfinovin Logo)"/></h1>
</p>
<p align="center">
<h1><img src="https://i.imgur.com/5Acgvi9.png" height="50%" width="50%" alt="Moonlight Game Streaming Logo"/></h1>
</p>

<h3>Setup for Client Gamestream</h3>

<p align="justify">

&#9312; Create a [ZeroTier Account](https://my.zerotier.com/) (No need to create a network)
  - Install [ZeroTier One](https://www.zerotier.com/download/) to your computer
    - Right-click the ZeroTier icon in your System Tray [bottom-right] on your Desktop Taskbar (on Windows)
    - Click "Join New Network "
    - Enter **8056c2e21c4b9c24**

&#9313; Download the [Moonlight Client](https://github.com/moonlight-stream/moonlight-qt/releases/tag/v6.0.0)
  - Open the program
    - Click the Gear icon [top-right]
      - Uncheck "Enable mouse control with gamepads by holding the 'Start' button"
      - You can further make other modifications to your liking
    - Go back and you should see a monitor called "ZTPC-EX"
    - If nothing is shown, click the Monitor Plus icon [top-right]
    - Enter **172.27.27.27** to join the "ZTPC-EX" monitor

&#9314; When joining a Game Session:
  - Click on "ZTPC-EX" to be prompted a Pin
  - Contact "ZaTaisho" (Me) for me to input your pin for you to join.
- If having trouble connecting, try:
  - Install [Moonlight Internet Hosting Tool](https://github.com/moonlight-stream/Internet-Hosting-Tool/releases/tag/v5.6.1-r2)
    - It's meant for those who wish to host, but it mainly opens the necessary ports for game streaming.

&#9315; Install [Delfinovin](https://github.com/Struggleton/Delfinovin/releases/tag/v3.0.0) if you want to use Gamecube Controllers:
  - Open the program and let it run in the background
    - Plug in your Gamecube Adapter and your controller, which should automatically connect
  - If program becomes unresponsive or controller stops working:
    - Open Task Manager > Find "Delfinovin" > End Task
    - Open the program again