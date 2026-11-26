# How does RustDesk work?
https://github.com/rustdesk/rustdesk/wiki/How-does-RustDesk-work%3F

# Apple / Google Store
- Google Store: We removed ourself from Google Store due to scamming, https://github.com/rustdesk/rustdesk/discussions/5660
> - Why do you do this?
>
> I know it does not make sense, but it is useful, though we can not control scammers switch to the other tools.
> - Why don’t other vendors do this?
>
> Both TeamViewer and AnyDesk have frequently been targeted by scams. You can verify this by searching online or checking their Reddit communities. I cannot answer why they haven’t implemented similar measures—you would need to ask them directly.
> - Can be self-hosting scammed?
>
> Yes, absolutely. In fact, many scammers use self-hosting solutions. They set up their own servers and trick users (often targeting seniors) into installing custom clients that connect to their self-hosted servers. However, it’s important not to confuse the concept of being scammed (social engineering) with being hacked (technical breaches). Self-hosting, when properly secured, remains a safer and more secure solution compared to SaaS, as it is harder to hack.
- Apple Store: https://apps.apple.com/us/app/rustdesk-remote-desktop/id1581225015

# How much does the community version of RustDesk server cost? 
The community releases are free of charge if you wish to self host, no license is required. 
# Can I host my own RustDesk server? 
- Yes, you can host your own RustDesk server 
- There's a guide here: https://rustdesk.com/docs/en/self-host/ 
# Where can I download RustDesk Server?
You can download RustDesk server from: 
- https://github.com/rustdesk/rustdesk-server
- [Docker Hub](https://hub.docker.com/r/rustdesk/rustdesk-server)

# The server is asking me for a license, where can I get one from? 
Please ensure you have downloaded the newest release of RustDesk server as licenses are no longer required for the community release.

Some users reported they could not pull latest RustDesk server with docker in some countries.
https://github.com/rustdesk/rustdesk-server/issues/184

# Config client for self-hosting
https://rustdesk.com/docs/en/self-host/client-configuration/

https://rustdesk.com/docs/en/self-host/client-configuration/hardcode-settings/

# What does the server do, why do I need it? 
- It is primarily used to help your RustDesk clients to find each other. 
- Once this is done, it helps you try and get a direct connection between them. 
- If this fails and your client and controlled devices cannot talk directly to each other, the relay part of side the server will be used to handle the connection. 
# I only use RustDesk for a few devices on my local network with no Internet connectivity... Can I still use RustDesk with direct ip access? 
Yes, you can! 

By default this is turned off for security, however if wish to allow this you can do so by doing steps below: 
- Enable direct ip access on controlled side (the machine you wish to control) 
![image](https://github.com/user-attachments/assets/f9dce8a5-da59-4cb0-a168-eaaff3a2cd6e)
- On the client you are connecting from you can now input the Local IP address or host name the address box and click connect. 
- the connection is unecrypted, please do not send us issue about this.
- You can not use hostname, because we do not it is id or a name, but there is a workaround, https://github.com/rustdesk/rustdesk/discussions/5833

# Change id, addressbook/api/login and web console?

https://github.com/rustdesk/rustdesk-server/issues/22

https://github.com/rustdesk/rustdesk/discussions/570

https://github.com/rustdesk/rustdesk/issues/509 

# Bulk delete on web console

Please select devices you want to delete by query, disable them first, then choose disabled and offline devices, you can see bulk delete then. You can only see this bulk delete button when your selected devices are all disabled and offline.

<img alt="1b318f02-aaf0-4be7-9053-7a0191c98716" src="https://github.com/user-attachments/assets/d63382fd-9989-4251-a978-058417ac3262" />

# I do not want users see unassigned devices

Please go to “Settings" -> "Others" on web console, turn on "Only admin can access unassigned devices"


# Hardware requirement for RustDesk server.
The hardware requirements are very low, the minimum configuration of the cloud server is enough, and the CPU and memory requirements are the minimum. Regarding the network size, if the TCP hole punching direct connection fails, the relay traffic will be consumed. The traffic of a relay connection is between 30k-3M/s (1920x1080 screen), depending on the resolution settings and screen update. If it is only for office work demand, the traffic is around 100K/s. 


# X11 error: connection refused (login as root)

https://github.com/rustdesk/rustdesk/issues/2573#issuecomment-1408672281

# How to update RustDesk server?

https://github.com/techahold/rustdeskinstall/issues/30

# Some RustDesk Server installer
https://github.com/techahold/rustdeskinstall

https://github.com/elico/rustdesk-ansible-installer

# About self-hosting setup

- Most users can make it work following the tutorial: https://rustdesk.com/docs/en/self-host/rustdesk-server-oss/install/ and here is another good tutorial https://www.linkedin.com/pulse/building-your-own-remote-desktop-solution-rustdesk-cloud-montinaro-bv94f
- Ensure there is only one `hbbs` process running on your server
- [Key mismatch](https://www.reddit.com/r/rustdesk/search/?q=key+mismatch&cId=d555648b-dbf7-46dd-8fc8-dddb86ec9a07&iId=f47eef58-bcf0-4557-9687-ae79bb16eb4a)
- These videos should be helpful. https://www.youtube.com/watch?v=9nzHm3xGz2I and https://www.youtube.com/watch?v=EeFqj23jxMk. This one is also good, https://www.youtube.com/watch?v=OPVFVAnmpLk. Another one in French: https://www.youtube.com/watch?v=J7t32K5--cM
- This video for Windows, https://discord.com/channels/804630702657110016/804630702657110018/1254653367037329499, but it does not cover https and firewall etc.
- Most questions are about Linux and network, which can be Googled and ChatGPTed.
- How to Set Up a RustDesk Server with Docker: A Step-by-Step Guide, https://h3x0r.tech/setting-up-a-rustdesk-server-with-docker.
- Go to [Discord](https://discord.gg/nDceKgxnkV), there may be some nice users help you. Or search in the discord `welcome` channel, there are many users who have asked similar questions. Whenever, search is your best friend.
- If you host the server in your intranet with some type of routers, you may have network problem because of NAT hairping, 
https://github.com/rustdesk/rustdesk/wiki/FAQ/#deploy-rustdesk-server-in-intranet
- With nginx: https://github.com/rustdesk/rustdesk/issues/835#issuecomment-1162169296
- arm https://github.com/rustdesk/rustdesk-server/issues/125#issuecomment-1320943098
- Change id, addressbook/api/login and web console? https://github.com/rustdesk/rustdesk/wiki/FAQ#change-id-addressbookapilogin-and-web-console
- Windows
  - https://github.com/rustdesk/rustdesk/discussions/2152
  - https://pedja.supurovic.net/setting-up-self-hosted-rustdesk-server-on-windows/
  - https://www.reddit.com/r/rustdesk/comments/12g9jmi/installing_your_own_rustdesk_server_on_a_windows/
- firewalls https://www.reddit.com/r/rustdesk/comments/11u5aou/unable_to_connect_ubuntu_machine_to_selfhosted/

> **Again, the document is open source, modify it if you do not like it, https://github.com/rustdesk/doc.rustdesk.com**

## Video tutorials

<div align="left">
      <a href="https://www.youtube.com/watch?v=9nzHm3xGz2I">
         <img src="https://img.youtube.com/vi/9nzHm3xGz2I/0.jpg" style="width:100%;">
      </a>
</div>
<div align="left">
      <a href="https://www.youtube.com/watch?v=EeFqj23jxMk">
         <img src="https://img.youtube.com/vi/EeFqj23jxMk/0.jpg" style="width:100%;">
      </a>
</div>

<div align="left">
      <a href="https://www.youtube.com/watch?v=9nzHm3xGz2I">
         <img src="https://img.youtube.com/vi/9nzHm3xGz2I/0.jpg" style="width:100%;">
      </a>
</div>
<div align="left">
      <a href="https://www.youtube.com/watch?v=PDnqFnnbVHg">
         <img src="https://img.youtube.com/vi/PDnqFnnbVHg/0.jpg" style="width:100%;">
      </a>
</div>
<div align="left">
      <a href="https://www.youtube.com/watch?v=5WmoLqPkn98">
         <img src="https://img.youtube.com/vi/5WmoLqPkn98/0.jpg" style="width:100%;">
      </a>
</div>

# How does it work?

https://github.com/rustdesk/rustdesk/wiki/How-does-RustDesk-work%3F

# Access Logs?

> Our free public server does not persist access log yet.

> For custom clients, replace `RustDesk` in the path below with your custom client application name.

- Mac: 
  - Not install: `~/Library/Logs/RustDesk/RustDesk_rCURRENT.log`
  - Installed:
    - Controlled side: `~/Library/Logs/RustDesk/server/RustDesk_rCURRENT.log`
    - Control side: `~/Library/Logs/RustDesk/RustDesk_rCURRENT.log`
- Linux:
    - Controlled side: `~/.local/share/logs/RustDesk/server/RustDesk_rCURRENT.log`
                       Or `/root/.local/share/logs/RustDesk/server/RustDesk_rCURRENT.log` (old version)
    - Control side: `~/.local/share/logs/RustDesk/RustDesk_rCURRENT.log`
- Windows: 
  - Portable: `%AppData%\RustDesk\log\RustDesk_rCURRENT.log`
  - Installed: 
    - Controlled side: `C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk\log\server\` or `C:\Windows\SysWOW64\config\systemprofile\AppData\Roaming\RustDesk\log\server`
    - Control side: `%AppData%\RustDesk\log\RustDesk_rCURRENT.log`
- Android
  - v1.2.4 – v1.4.9: Follow the instructions in the screenshot below to access the logs.

![image](https://github.com/rustdesk/rustdesk/assets/71636191/ce224ff8-16cf-4d7e-9277-c106c08a927a)
  - v1.5.0 : See [this guide](https://github.com/rustdesk/rustdesk/issues/16581#issuecomment-6218794413) for instructions on accessing logs.

# log file rotation

> I assume that if the logs become very large, they could consume a significant amount of disk space. In general, how is this typically handled?

From the code, it keeps 31 log files only, so it won't fill up your disk.

https://github.com/rustdesk/hbb_common/blob/900077a2c2651336317f8094ea44074c48acd2a4/src/lib.rs#L407

```rust
                     .rotate(

                         Criterion::Age(Age::Day),

                         Naming::Timestamps,

                         Cleanup::KeepLogFiles(31),

                     )
```

# logs of `hbbs` and `hbbr` (RustDesk Server)

If you install with `install.sh` or deb, the logs files are `hbbr.log` and `hbbs.log` under `/var/log/rustdesk-server/`. 

If you install with `Docker`, please run `docker logs hbbs` and `docker logs hbbr`

# Wayland
Wayland is experimentally supported in nightly build (1.2), but with some limitations.

https://github.com/rustdesk/rustdesk/issues/4276#issuecomment-1537105758

# Change default options
![image](https://github.com/rustdesk/rustdesk/assets/71636191/68d1aa91-d59c-43ac-bd6e-dca6dbfe7c34)

# No sound
https://github.com/rustdesk/rustdesk/issues/4280#issuecomment-1543618744

# Sponsor open source RustDesk (Donate)
https://github.com/sponsors/rustdesk

https://ko-fi.com/rustdesk

# Why does self-hosting server need to configure a public key?

https://github.com/rustdesk/rustdesk/discussions/966#discussioncomment-6017364

# White screen on windows

https://github.com/rustdesk/rustdesk/issues/418#issuecomment-1595882547

# Nginx stream proxy

https://github.com/rustdesk/rustdesk-server/issues/265

# Keyboard translation modes

>  RustDesk >= 1.2.0

<img width="158" alt="image" src="https://github.com/rustdesk/rustdesk/assets/71636191/44cf2b80-de97-4ea3-ba1d-73acedb6c636">


- Map mode

With "Map 1:1", all keys are mapped from the local to the remote keyboard based on their position. For example, the key "q" on a local QWERTY keyboard will transmit an "a" character if connected to a remote device with an AZERTY keyboard.

This mode is not recommended for office work but it can be useful if the remote device uses specialty software to map macros to specific keys.


- Translate mode

When "Translate" is selected, all keys will be transmitted to the remote endpoint as if the local keyboard layout is active on the remote device.

However, this layout mode may cause problems with certain programs such as video games as they use scan code to process the key presses.

> please ensure your input source is "Input source 1", and you need to grant the "Input Monitoring" permission on macOS, https://github.com/rustdesk/rustdesk/discussions/14339#discussioncomment-15845643

- Legacy mode

This mode is for compatibility with RustDesk <= 1.1.9.

# Force relay

>  RustDesk >= 1.2.0

Some users experience connection problems with `10054` or `deadline has elapsed` (https://github.com/rustdesk/rustdesk-server-pro/discussions/325, broken pipe (os error `32`) error code. Try to add the suffix '/r' to the remote ID.

<img width="295" alt="image" src="https://github.com/rustdesk/rustdesk/assets/71636191/98d601ea-f84a-447e-a93b-f48a07850796">

or 

![image](https://github.com/rustdesk/rustdesk/assets/71636191/e5df3d73-6656-43ad-ba7e-557e7a4873ed)

## You can force to use relay for all connections in web console of Pro.

![image](https://github.com/user-attachments/assets/7f3c737e-aeca-4b7e-94da-dba2e2698b75)


# Headless Linux Support
https://github.com/rustdesk/rustdesk/wiki/Headless-Linux


# Run in docker

https://github.com/rustdesk/rustdesk/pull/7811#issuecomment-2072965054

# Can not open issue on Mac/OSX

Please go to macOS "Settings" → "Privacy & Security" → "Security" and allow the app to run first.

https://github.com/rustdesk/rustdesk/discussions/5631#discussioncomment-6943538

# Mac input/record permission
https://github.com/rustdesk/rustdesk/issues/3261#issuecomment-1446360067
https://github.com/rustdesk/rustdesk/discussions/7762#discussioncomment-9175161

# Performance issue on win11
https://www.reddit.com/r/rustdesk/comments/17ajz0x/windows_11_and_remote_desktop_performance_is/

# Windows UAC
When you run RustDesk on Windows without installation (installed version does not have this issue), you will find the window is freeze when you open system settings, task manager etc. This is classic Windows UAC limitation. You can avoid this by accepting the connection with elevation or requesting elevation from menu of controlling window, or run as admin, or install it on controlled side.

![image](https://github.com/rustdesk/rustdesk/assets/71636191/c26acbf5-6b2d-440a-8e24-0266fc8520c4)
![image](https://github.com/rustdesk/rustdesk/assets/71636191/5a8ed96e-3d2d-4ef0-a4db-023869aa66cf)

# Detailed UAC process

1, Even if the controller enters the administrator username and password in the RustDesk elevation prompt, someone on the remote side still needs to confirm it. However, the remote user does not need to enter the password—just click to approve.

2, During software installation, if a UAC prompt appears before the RustDesk elevation prompt, and this initial UAC requires a password, then simply click Cancel on the first UAC prompt, and then approve the RustDesk UAC prompt instead. After that, retry the installation. This time, the controller will be able to see the UAC prompt directly in RustDesk and can enter the administrator password.

So when a UAC prompt appears during installation, the correct steps are:

a. A UAC prompt pops up during installation. The controller requests elevation and enters the administrator username and password in the RustDesk prompt.

b. The user on the remote side rejects the first UAC prompt (which requires a password) and then approves the second RustDesk prompt (which doesn't require a password). At this point, RustDesk is successfully elevated.

c. Re-attempt the installation. Now the UAC prompt will be visible directly inside RustDesk, and the controller can enter the admin password.

Alternatively, you can preemptively elevate by selecting ["Elevate" from the RustDesk menu](https://github.com/rustdesk/rustdesk/wiki/FAQ#windows-uac). This will trigger the RustDesk UAC prompt directly on the remote side, which the user only needs to approve. Once elevated, the controller can perform installations and input UAC credentials as needed.

I have recorded and combined videos of both methods on the controller side into one screen for comparison. Please check the attachments:

elevate_when_needed.mp4 shows the case where a password is entered after a UAC appears (I used running CMD as administrator to simulate the installation).

elevate_from_menu.mp4 shows the case where elevation is initiated directly from the menu, allowing direct password entry.

Please review the videos and the description above to check if there are any differences in behavior depending on the situation.

Also, make sure you're entering the correct account format, depending on whether you're using a local or domain account.

> Case: The issue was simply that I had initially used just administrator instead of `zentrale\administrator`.
Once I used the correct format along with the password, it worked perfectly.

How to check what type of account you're using:

1. Open Command Prompt or PowerShell.
2. Run: `whoami`
3. You will see output like:

- `MYPC\Administrator` → local account
- `CORPDOMAIN\AdminUser` → domain account

 If you're using a local account:

- Just enter the username only (no prefix).
- Example: Administrator

 If you're using a domain account:

- Use the format: `DomainName\Username`
- Example: `CORPDOMAIN\AdminUser`


> elevate_when_needed.mp4


https://github.com/user-attachments/assets/ed875a35-8a91-4932-915c-d94556dd6c34


> elevate_from_menu.mp4

https://github.com/user-attachments/assets/7648e8a7-3775-4d92-8cce-8ca69156c81f

# Access devices on another self-hosted or public server (multiple self-hosted servers)
https://github.com/rustdesk/rustdesk/issues/6198#issuecomment-1794694273
![image](https://github.com/rustdesk/rustdesk/assets/71636191/9f61f06d-5b28-4787-b783-b7f1eb5d6430)

# Use domain instead of ip for direct ip access.
https://github.com/rustdesk/rustdesk/discussions/5833

# Why Pro?

"With the Pro version, can you make a client with all server settings in it easy?"
> Yup, fairly easy, as long as you have a basic understanding of Linux. All you need is a fresh linux setup on a small VM or server (2GB Ram, 2 CPU)
"Is it a good alternative for anydesk or TeamViewer for a msp connecting to a lot of different pc's and company's?"

*It's an OUTSTANDING alternative for both, but especially TeamViewer. Using RustDesk with an internal Relay Server helps show how buggy, slow and bloated TeamViewer is (even the paid version), which we moved away from.*
> It's difficult to accurately describe how fast and lean RustDesk remote desktop connections are with your own server. The Web Gui you get with the paid version is outstanding and feature rich. Some of it's features include the ability to setup user accounts to manage the server, and the ability of users to login to the server to see all machines listed, and login to any of those machines with a single click, shared address book, custom client generator with your icon, logo, configuration, preset settings, and name.

> The paid version also provides a number of security features not available with the free version, such as extensive logging (login attempts, time/date stamp, originating IP) and client machine management.

# Workaound of X11 connection refused issue
https://github.com/rustdesk/rustdesk/discussions/5095#discussioncomment-8768671

> I also hit this in arch kde x11 session.
> ```
> sudo pacman -S xorg-xhost
> ```
> add below in my `.bashrc` solve my problem (which enables local root can access you X11 even without $XAUTHORITY)
> ```
> xhost +local:root > /dev/null 2>&1
> ```

# WOL (wake on lan)

https://github.com/rustdesk/rustdesk/discussions/1249

# SOCKS5 proxy failure
https://github.com/rustdesk/rustdesk/discussions/6398#discussioncomment-9065991

# Connecting

Ensure your relay server (`hbbr` which uses TCP `21117` port) is running on the same server of `hbbs`.

![image](https://github.com/user-attachments/assets/90c51c37-8ec4-4bcf-96e3-e8d21b60c878)

- [Case 1](https://github.com/rustdesk/rustdesk-server-pro/issues/939)

> User: All other devices can connect and work normally, except for one specific device. However, this device does show as online.
>
> RustDesk: Please try `telnet server-ip 21116` and `telnet server-ip 21117` on the controlled side.
>
> User: Both telnet worked, but I tried to connect from the problematic device to other devices and encountered error: ***invalid public key***
>
> RustDesk: That's the problem. Please set correct public key on the controlled client. https://github.com/rustdesk/rustdesk/wiki/FAQ#key-mismatch

- Case 2
> User: We are currently experiencing major problems connecting to a large number of clients. Some connections work without problems, but for most, the connection window "Connecting" appears, the circle spins, and then nothing else happens.
> 
> User: Never mind, the relay server wasn't listed after the update. We run the server on a Synology Docker container.


- Case 3
> User: 1- When connecting from any router to any other router without a firewall, the connection works correctly and you don't encounter any problems.
> 2- When connecting from a regular router to a router with an OpenSense or PFSense firewall, the connection doesn't work. However, the reverse works correctly.
>
> RustDesk: Could you please do the following for both directions of the connection (A → B and B → A)?
> 
> Perform an A → B connection attempt, then collect the newly generated hbbs and hbbr logs.
> 
> Perform a B → A connection attempt, then collect the newly generated hbbs and hbbr logs again.
> 
> Please make sure to clearly separate the logs for each direction. We will use them to compare whether the IP used to connect to the ID/relay server is different in each case.
> 
> RustDesk: We can now confirm that the connection is being successfully established each time. However, the PeerInfo is not being received via the relay, which indicates that the firewall is likely blocking or interfering with the communication between the client and the relay server.
> 
>RustDesk: Please try allowing traffic to and from rustdesk-p.mrwn.site:60253 in your firewall.
>
>User: It's working! 

# The connection is interrupted every 10-15 seconds

Check `C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk\log\server\RustDesk_rCURRENT.log`, if there is something as below.

```
[2024-09-03 02:01:37.719270 +03:00] INFO [src\server\connection.rs:3105] #1524 Connection closed: connection manager error: Failed to launch ["--cm"] with session id 1:..... (os error 740)
```

This is because of something related to permissions, here is a solution.

https://github.com/rustdesk/rustdesk-server-pro/discussions/382#discussioncomment-10525725

Edit: 

> `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers`:
>
> Value name: C:\Program Files\RustDesk\rustdesk.exe
>
> Value data: RunAsInvoker

# `deadline has elapsed`

Try out [force relay](https://github.com/rustdesk/rustdesk/wiki/FAQ#force-relay) first. If it does not work, please check the possible reasons below:

- You do not install [`hbbr`](https://github.com/rustdesk/rustdesk-server-pro/discussions/372#discussioncomment-10475836) yet
- https://github.com/rustdesk/rustdesk-server-pro/discussions/386#discussioncomment-10631971
- The controlled side is configured with wrong key 

Please check [access logs](https://github.com/rustdesk/rustdesk/wiki/FAQ#access-logs) on the controlled side, along with the [`hbbs` and `hbbr` logs](https://github.com/rustdesk/rustdesk/wiki/FAQ#logs-of-hbbs-and-hbbr-rustdesk-server); you can find more clues.

- One user had below error in their access log sometimes. There seems complex networking problem between the pc and the `hbbr` server. Later he resolved this by migrating `hbbs/hbbr` to another machine.

> [2025-02-28 09:43:37.354355 -06:00] ERROR [src\server.rs:246] Failed to create relay connection for *.*.*.*:63731 with uuid 2dcd80ff-0169-4cfa-ab02-a72154e0ac65: deadline has elapsed

# Connection reset by the peer
- Try out using force relay https://github.com/rustdesk/rustdesk/wiki/FAQ#force-relay.

- If it is windows portable, it may be caused by the Windows Firewall Dialog, since the first P2P connection attempt will give rise to a TCP listening port. To avoid this, for custom client, you can set below option. Otherwise, you can use force relay https://github.com/rustdesk/rustdesk/wiki/FAQ#force-relay.

![image](https://github.com/rustdesk/rustdesk/assets/71636191/5e16205d-c509-497a-bada-195291337f5e)

- Check if your relay server (`hbbr`) is using the same key as `hbbs` (also ensure the controlled side uses correct key). You can see some errors related to "connection to relay server" in https://github.com/rustdesk/rustdesk/wiki/FAQ#access-logs on controlled side.

```
[2025-06-06 14:02:38.370839 +08:00] INFO [src\rendezvous_mediator.rs:421] create_relay requested from 12.23.45.67:23108, relay_server: 150.109.58.178:21117, uuid: 2f9ec2fc-2f0e-4002-8e81-eb0eb1241d0b, secure: true
[2025-06-06 14:02:38.419275 +08:00] ERROR [src\server.rs:264] Failed to create relay connection for 12.23.45.67:23108 with uuid 2f9ec2fc-2f0e-4002-8e81-eb0eb1241d0b: Reset by the peer (os error 10054)
```

  You can find the key from [logs of `hbbs` and `hbbr`](https://github.com/rustdesk/rustdesk/wiki/FAQ#logs-of-hbbs-and-hbbr-rustdesk-server). You can find the key (something like `[2025-06-06 05:53:48.166257 +00:00] INFO [src/relay_server.rs:604] Key: SsdfdsjTmSQx5Wx4FtcEFqtECfs1nV8QedBR+xpnrK0LM=
`) in the header of the logs file.

  It may be caused by using wrong volumns mapping in docker compose file, please strictly follow https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/installscript/docker/#docker-compose, or you changed `hbbs` key but forgot to sync to `hbbr` (and restart), or some other reasons.
 > We have seen two cases having this `hbbr` key issue while upgading RustDesk server.

- If your cloud instance has problem with `21117` connection.

An user reported this, the `hbbr` logs below show the relay succeeded but close (It is FIN close, not RST) quickly. This indicated the connection closure likely occurred mid-stream between the server and client, leading us to suspect a cloud provider issue. The problem was indeed resolved after the user migrated to a new cloud instance.

```
[2025-06-06 05:59:42.978845 +00:00] INFO [src/relay_server.rs:475] New relay request 6b07fbd4-4f29-4721-807b-7c8bd1f6fb02 from [::ffff:114.5.43.33:49925
[2025-06-06 05:59:43.138847 +00:00] INFO [src/relay_server.rs:459] Relay request 6b07fbd4-4f29-4721-807b-7c8bd1f6fb02 from [::ffff:11.12.29.91]:22903 got paired
[2025-06-06 05:59:43.138871 +00:00] INFO [src/relay_server.rs:465] Both are raw
[2025-06-06 05:59:43.138910 +00:00] INFO [src/relay_server.rs:471] Relay of [::ffff:11.12.29.91]:22903 closed
```

# Failed to connect via rendezvous server: Please try later

Ensure the controlled side can connect to `hbbs` with tcp `21116` port (`telnet server-ip 21116`)

https://github.com/rustdesk/rustdesk/issues/388#issuecomment-1915892570

Case study: 

- Case 1

> RustDesk: What happened lately?

> User: Nothing, our rustdesk works since 8 months. But this morning it’s doesn’t work, even after restarting the docker.

> RustDesk: I believe there is some unawared router/network or firewall change on your side causing the problem. You can check access log (controlled device) to see if there is something different. https://github.com/rustdesk/rustdesk/wiki/FAQ#access-logs

> User: Thanks, you have the true answer. The issue come from our Fortinet Client.

- Case 2

The controlled side works fine with UDP `21116` port, but it can not connect to the `hbbs` server with TCP `21116` port.

![image](https://github.com/user-attachments/assets/db2be786-89e3-4a2a-9702-d511fa453feb)

- Case 3

> User: I'm having this error when one of my employees tries to connect to a Samsung s20 (pic attached). All devices work fine for me, including the s20 He can connect to the google pixels fine, just no the s20 I have also had this issue as well, but it just goes away. He has always had the issue.

> RustDesk: A possible reason is that UDP is blocked on your devices. Could you try out this advanced option, https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#disable-udp ? with this option on custom client, it will not use UDP any more (only use TCP)

> User: Thank you this worked! Much appreciated.

- Case 4

> User: I enabled "disable-udp=Y", but still had the same issue.
>
> RustDesk: Could you try force relay, https://github.com/rustdesk/rustdesk/wiki/FAQ#force-relay
>
> User: Great, it works. How can I set it for all connections?
>
> RustDesk: You can set it on web console.

![image](https://github.com/user-attachments/assets/fd31db2b-4975-4f0e-900f-9b1efd90171a)

# Failed to secure tcp:Handshake failed: invalid public key from rendezvous server: Please try later 

Please check `Setting` -> `Network` -> `Id/relay server` on rustdesk client, and the the screenshot of `Settings` -> `Key` on the web console. Need to confirm they have the same key (public key). 

# Failed to secure tcp: deadline has elapsed: Please try later

If you run `hbbs -k ...`, make sure the the value of `-k` is the private key rather than the public key.

# Deploy RustDesk server in intranet.

First you should set relay server with public ip (you need to fix NAT hairping problem to use public ip in intranet first) explicitly on "settings" -> "relay" of web console. Or you can set relay server (public ip) explcitly on controlled side (remote side, the device you want to control).

Try [force relay](https://github.com/rustdesk/rustdesk/wiki/FAQ#force-relay) if you encounter connection problem.

Go to [access logs](https://github.com/rustdesk/rustdesk/wiki/FAQ#access-logs) on controlled side, you can see more details about failures, also check connection logs `%AppData%\RustDesk\log\RustDesk_rCURRENT.log` on controlling side.

If you host the server in your intranet with some type of routers, you may have network problem because of NAT hairping.

> --> c:\Windows\System32\etc\hosts: add "192.168.232.10 name.mydomain" and this way all the internal hosts will resolve name.mydomain like an internal IP address instead of the external IP.

Here is how ChatGPT explains NAT hairping.

> Now, let's say you're inside your network, on your laptop, and you try to access that same web server using its public IP address or domain name.
>
> - Without NAT Hairpinning: Your request goes to your router, which sees that the destination IP is its own public IP. Normally, the router expects traffic destined for its public IP to come from the internet (external network). It might get confused, or simply not know how to route the traffic back to the internal server, and the connection will fail.
>
> - With NAT Hairpinning: When your router has NAT Hairpinning enabled, it recognizes that the request from an internal device is destined for its own public IP (which is also configured to forward to an internal server). Instead of sending the request out to the internet and then trying to route it back in (which is inefficient and often fails), the router intelligently redirects the request directly back into the internal network to the correct internal IP address of the server.

Also we high recommend you deploy on cloud instance which make your life quite simple, here is an example.

> User: Well, I DID deploy the server in intranet (LAN) but I also am using DNS and DID set up a DNS re-write to the LAN version of the Rustdesk server IP for intranet endpoints but I am still having these issues. I did #2 here: https://rustdesk.com/docs/en/self-host/nat-loopback-issues/, The NAT hairpinning *might* explain the lack of connectivity to an onsite endpoint that has VPN turned on. But it does not explain me being unable to remote control offsite endpoints from campus...
>
> ...
>
> ...
>
> User: I just migrated it to a Linode instance and redirected DNS and everything is good now. Thanks for your help!


One simple solution for NAT hairping (loopback) is that both internal and external use domain. Internally, use an internal DNS Server (or modify your hosts file) to point the domain to an intranet IP.

https://rustdesk.com/docs/en/self-host/nat-loopback-issues/

https://www.reddit.com/r/rustdesk/comments/13fkdyd/comment/jjvm6j1/?utm_source=share&utm_medium=web2x&context=3

https://github.com/rustdesk/rustdesk-server/issues/24#issuecomment-1234029480

https://github.com/rustdesk/rustdesk/issues/732#issuecomment-1300514997

https://github.com/rustdesk/rustdesk/issues/732#issuecomment-1319433120

https://www.reddit.com/r/rustdesk/comments/1174mgw/comment/j9e9avt/?context=3

https://github.com/rustdesk/rustdesk-server/issues/200#issuecomment-1543710510

https://github.com/rustdesk/rustdesk-server/issues/134#issuecomment-1303437173

https://github.com/rustdesk/rustdesk-server/discussions/353#discussioncomment-8427782

NAT Reflection Mode: https://www.reddit.com/r/PFSENSE/comments/fp9h1f/can_someone_explain_to_me_what_is_nat_reflection/

![image](https://github.com/user-attachments/assets/70c05272-1b37-489e-bc48-178f6628e809)
![image](https://github.com/user-attachments/assets/1831bd14-f7db-4065-ac9f-9ba5f18ab8ef)

> Also make sure your relay server has correct key, https://github.com/rustdesk/rustdesk/issues/7358

# Setup via NAT

> Thanks for the [access logs](https://github.com/rustdesk/rustdesk/wiki/FAQ#access-logs) and [hbbr logs](https://github.com/rustdesk/rustdesk/wiki/FAQ#logs-of-hbbs-and-hbbr-rustdesk-server). The logs are consistent with a hairpin NAT / NAT loopback issue.
> https://github.com/rustdesk/rustdesk/wiki/FAQ#deploy-rustdesk-server-in-intranet
>
> Your public-side client is reaching `hbbr` successfully, but the internal/VPN-side client is timing out when it tries to connect to the relay using the public hostname [rustdesk.abc.com:21117](http://rustdesk.abc.com:21117/). Because that side never reaches `hbbr`, the relay session cannot pair.
> 
> What the logs show:
> - Relay works when internal/routed addresses are used. `hbbr` shows successful pairing for internal addresses such as 1.4.x.5 and 1.201.x.2.
>
> - For the failed session 02e684ed-42f7-4646-92a5-89e54a2246f8, `hbbr` logged only one side of the relay request, from 207.x.x.76.
>
> - On the internal/VPN-side client, RustDesk logged:
> Failed to create relay connection for [1.4.x.5:49597](http://1.4.x.5:49597/) with uuid 02e684ed-42f7-4646-92a5-89e54a2246f8: deadline has elapsed
>
> - That means the internal/VPN-side client could not reach the relay through the public hostname, so the session never paired.
>
> Recommended fixes:
> - Split DNS (recommended): resolve [rustdesk.abc.com](http://rustdesk.abc.com/) to the server’s internal IP for LAN/VPN clients, while external clients continue using the public IP.
>
> - Enable hairpin NAT / NAT reflection on the firewall, if supported.
>
> Since your clients can already reach the server over routed VPN tunnels, prefer the internal route instead of sending LAN/VPN clients out to the public IP and back in again.
>
> If needed, use a separate public relay server, though this is usually unnecessary if split DNS or proper internal routing is configured.
```

# How to insert CTRL-ALT-DEL

<img width="432" height="336" alt="49853fdf-571a-4a5e-ac63-899a7a77c78c" src="https://github.com/user-attachments/assets/36f44ca3-c6b3-4bd1-ac06-8edd9b25d0ce" />

# CTRL-ALT-DEL does not work

- Make sure you install RustDesk on Windows, a system service is required for this so you have to install
- Check if `HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\SoftwareSASGeneration`registry have correct value, 1 or 3. https://knowledge.broadcom.com/external/article/21517/ctrlaltdel-does-not-work-on-remote-contr.html

# Unable to display image despite screen sharing being enabled on Android
We encountered this issue when there are multiple RustDesk clients operating on Android, one being the public release and the other a custom client. If you initiate the service of one client and subsequently start the service of the other, you will not be able to retrieve an image. To rectify this, you must forcibly close the first client (making sure it's not running in the background) and then restart the other one. If the issue persists, please reboot your Android device.

# Modify Login Screen (gdm) session from Wayland to X11
https://rustdesk.com/docs/en/client/linux/#login-screen
Above may not work in some distro or gnome version, here is fix (may be not proper) https://github.com/rustdesk/rustdesk/issues/8106#issuecomment-2122537264

# Prevent Android service from being killed by the system
https://github.com/rustdesk/rustdesk/issues/6192#issuecomment-1848358333

# Command line

https://github.com/rustdesk/rustdesk/discussions/3980#discussioncomment-11172341

# `--assign` command line

https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/console/#assign-via-token-from-command-line

# Command line output on Windows
By default `rustdesk.exe` in command line on Windows has no output, you have to run it like below.

- cmd.exe: `rustdesk.exe <args> | more`, e.g. `rustdesk.exe --get-id | more`

- PowerShell: `rustdesk.exe <args> | Out-String`, e.g. `rustdesk.exe --get-id | Out-String`

https://github.com/rustdesk/rustdesk/discussions/6377#discussioncomment-8094952

# Run in iOS simulator

https://github.com/rustdesk/rustdesk/discussions/5345#discussioncomment-6772568

**Instructions to run RustDesk on iOS Simulator [MacOs Apple Silicon]:**

- Follow the [CI for ios](https://github.com/rustdesk/rustdesk/blob/master/.github/workflows/flutter-build.yml#L379) till
https://github.com/rustdesk/rustdesk/blob/662a768d8382c7de22321e1a2646e8c7bee4f12b/.github/workflows/flutter-build.yml#L436
- Make sure to use target `x86_64-apple-ios` instead of `aarch64-apple-ios` here 👆 
- Try `flutter run` and you might get some path error. So search and replace code containing path `target/aarch64-apple-ios` to `target/x86_64-apple-ios`
- Now you will run into some errors related to architecture mismatch. To fix this add the following to your Podfile

```diff
post_install do |installer|
  installer.pods_project.targets.each do |target|
    flutter_additional_ios_build_settings(target)
    target.build_configurations.each do |config|
      config.build_settings['IPHONEOS_DEPLOYMENT_TARGET'] = '11.0'
+      config.build_settings["EXCLUDED_ARCHS[sdk=iphonesimulator*]"] = "arm64 i386"
    end
  end
end
 ```
Source: https://github.com/flutter/flutter/issues/94914#issuecomment-992898782
- `flutter run` 👍 

# Why do Custom Clients have to be built on a shared build server

https://github.com/rustdesk/rustdesk/discussions/13769

# how to prevent public clients from connecting to my installation?

https://www.reddit.com/r/rustdesk/comments/1qq56t1/rustdesk_pro_how_to_prevent_public_clients_from/

# Custom Client for iOS

https://github.com/rustdesk/rustdesk/discussions/9095#discussioncomment-11023197

# Failed to log in with custom client build or public release with wrong API settings.

![image](https://github.com/rustdesk/rustdesk/assets/71636191/aeca9ef3-d38e-4925-9234-c15cff29589b)

> This is usually because your custom client was built before you set up `https`.

Please go to custom clients of web console, modify `API` below to correct url, e.g. https://rustdesk.example.com (please remember to remove `:21114`), then rerun the build to get a new custom client with the new `API` value (the same as web console address). If it is not custom client, please go to RustDesk client `Settings` -> `Network`, set correct `API` (the same as web console address).

![image](https://github.com/user-attachments/assets/6531cd18-27b9-4560-928f-eab9e3d8b66a)

Here is a good example, https://github.com/rustdesk/rustdesk/discussions/8999

If you set `21114` as the `https` port, please check https://github.com/rustdesk/rustdesk/discussions/10922#discussioncomment-12336832

# An issue with custom logos

User: Under Customer Clients, even clients created before mid-January the logos are no longer displayed.

<img width="738" height="249" alt="image" src="https://github.com/user-attachments/assets/b640d992-b71f-43a7-bfa9-79add560a012" />

RustDesk:  Check Network response in Chrome DevTools

Because even previously created custom clients no longer display their icon/logo, we need to verify whether the data is still returned by the backend.

Please do the following:

- Open the Web Console in Google Chrome
- Press F12 to open Developer Tools
- Go to the Network tab
- Then open one of the affected Custom Clients
- Click the corresponding request in the Network list
- Check the Response tab

User: I got this.

<img width="858" height="484" alt="a52c9725-6867-4652-8704-138f72d566f5" src="https://github.com/user-attachments/assets/a3c07e3e-5d37-4e09-b5f7-c42b5a9dd9ac" />

RustDesk: In the developer tools console, the error logs indicate that the Content Security Policy (CSP) is blocking the loading of Base64 images. We can also see in the Network panel that the Base64 images fail to load. Could you please confirm if there have been any recent changes to the site's Content-Security-Policy settings?

Also, could you clarify what proxy software is being used—is it Nginx? If possible, could we take a look at the RustDesk website’s Nginx configuration?

User: we found the rule that blocked the images in Nginx.

The following rule blocked the Images:

```
add_header Content-Security-Policy "img-src 'self';connect-src 'self'; frame-ancestors 'self'; block-all-mixed-content; upgrade-insecure-requests;" always;
```

We have added some new rules in January, to improve the security of our hosted websites.

This rule was one of them.

Your reference to Nginx brought it to our attention.

We weren't aware that the changes had an impact on rustdesk, as everything else was running normally.

# Connectivity Issues with Console and Client

<img width="483" height="112" alt="53690566-c324-417b-9c3c-f2d44990acea" src="https://github.com/user-attachments/assets/80a09785-d18b-4e07-9814-38b8ba590321" />

> User: Need assistance resolving this issue: I’m having issues connecting to both the Web Portal (21114) as well as the client’s “Accessible Devices’ tab. The issue appears to only be from one location.
>
> RustDesk: May I ask if the issue has now been fully resolved? When you mentioned "the issue appears to only be from one location", would that mean it only occurred on a single device? It’s quite possible that the device experienced a temporary network issue. If you encounter a similar problem in the future, you may try restarting the device or the server.
>
> User: That’s correct, the issue occurred on my home computer, not 100% sure what happened to cause it though, I even reinstalled the OS believing it was my specific computer initially.
>
> The odd thing was that, after trying it on a second computer (laptop) on my home network, the issue appeared to be intermittent.  I could log into the RustDesk and see and connect to my remote computers.  But after a few minutes, I would then start having issues connecting to a different remote computer which would be resolved by a reboot of my laptop; the issue would then repeat.  This led me to believe that it was an issue with my router, but I couldn’t reboot it at that time.
>
> Then, I tried again yesterday morning and found that I was no longer having any issues.  At this point, I still believe it was the router but I’m not sure what caused it; I’ll need to review the logs later.

# Connection Log or device name on devices page of web console is empty
Actually it is the same problem as above, [set correct `API` (the same as web console address)](https://github.com/rustdesk/rustdesk/wiki/FAQ#failed-to-log-in-with-custom-client-build-or-public-release-with-wrong-api-settings), you have wrong API settings. 

The simplest way to verify the API configuration is to log in on client and check if you encounter any error messages as https://github.com/rustdesk/rustdesk/wiki/FAQ#failed-to-log-in-with-custom-client-build-or-public-release-with-wrong-api-settings

> Please double confirm the API address used for building the custom client, especially some were built before you configured https or domain etc.

![image](https://github.com/user-attachments/assets/6531cd18-27b9-4560-928f-eab9e3d8b66a)

You probably have one of below mistakes.
- You changed api from `<ip>:21114` to `<domain_name>:80`, and blocked `21114`, but you still use `<domain_name>:21114` or forget to modify. So please double confirm, change api to `http://<domain_name>:80` (`:80` is not required, it is the default http port)
- You changed from http to https, and blocked `80`, but you still use `http:<domain_name>` or use `https://<domain_name>:21114` or forget to modify, So please double confirm, change api to `https://<domain_name>:443` (`:443` is not required, it is the default https port). Be careful here, it is `https` rather than `http`.
- `21114` tls port is changed to `443` by rustdesk, https://github.com/rustdesk/rustdesk/discussions/10922#discussioncomment-12336832

For further diagnose, please check the logs on the controlled device for entries similar to `DEBUG [src/server/connection.rs:1103]` error sending request for url. The log file path can be found here: https://github.com/rustdesk/rustdesk/wiki/FAQ#access-logs.

Another extreme case is when the user cannot see devices on the devices page for some time, yet they can still connect. Later, the user discovered the server was in an unstable condition. After redeploying on a new server, everything worked fine.

# Unexpected character when log in

![image](https://github.com/user-attachments/assets/be242a81-298c-43c5-a9c3-c165aeb6600e)

It might be because you used wrong port like this https://github.com/rustdesk/rustdesk-server-pro/issues/396#issuecomment-2564914847

It also might be because you should use https but you used http like this https://github.com/rustdesk/rustdesk-server-pro/discussions/537#discussioncomment-12200960


# Impossible to get Android input permission

https://github.com/rustdesk/rustdesk/issues/4023#issuecomment-1566588786
https://github.com/rustdesk/rustdesk/discussions/6241#discussioncomment-10262867

# Install/Upgrade from command line on Windows.

On our [release page](https://github.com/rustdesk/rustdesk/releases/latest), there are `exe` and `msi` files, both can be used to install on Windows. If you are our Pro users, you can choose to build `exe` or `msi` on custom client edition page.

- If you use the exe file: `.\rustdesk.exe --silent-install`
- If you use the msi file: `msiexec /i .\rustdesk.msi /quiet`

# How to use TCP tunneling (port forwarding).

Below is an example of forwarding local 24 port to remote 22. Then you can access remote with `ssh localhost -p 24`.

![image](https://github.com/rustdesk/rustdesk/assets/71636191/3f19e34b-6f0c-435a-adc2-bce27118abf5)

![image](https://github.com/rustdesk/rustdesk/assets/71636191/e0235a5e-9e55-44cb-808e-383d41c69ccc)

# DDNS
https://www.reddit.com/r/rustdesk/comments/1ejw8l3/self_hosted_and_dynamic_ip_question/

# How to separate the tabs (enable the separate window mode)?

https://github.com/rustdesk/rustdesk/discussions/2889#discussioncomment-6514549

![image](https://github.com/user-attachments/assets/e0fea4de-fe6c-4978-93ff-5879fc8412a8)
![image](https://github.com/user-attachments/assets/047a5c6f-0264-474a-977c-60dffc2aaf84)

# API of RustDesk server Pro

Please [create a token](https://github.com/rustdesk/rustdesk-server-pro/discussions/182#discussioncomment-9083837) with `Read and write` of `user/device/audit/ab` `Permission` first.

- Devices: https://raw.githubusercontent.com/rustdesk/rustdesk/master/res/devices.py

Example of disable/delete offline devices: https://github.com/rustdesk/rustdesk-server-pro/discussions/182#discussioncomment-9083837

Here is a PowerShell version written by our client. https://github.com/rustdesk/rustdesk-server-pro/discussions/854

- Users:  https://raw.githubusercontent.com/rustdesk/rustdesk/master/res/users.py.
```
# Noted: here, all name containing `test` will be returned
python3 users.py view --url http://rustdesk.yourcompany.com --token <token> --name test
python3 users.py disable --url http://rustdesk.yourcompany.com --token <token> --name test
python3 users.py enable --url http://rustdesk.yourcompany.com --token <token> --name test
```
- Audit logs: https://raw.githubusercontent.com/rustdesk/rustdesk/master/res/audits.py

Example: https://github.com/rustdesk/rustdesk/pull/12989

- Address book: https://raw.githubusercontent.com/rustdesk/rustdesk/master/res/ab.py (Pro version >= 1.6.5)

Example: https://github.com/rustdesk/rustdesk/pull/12989

- Strategy: https://raw.githubusercontent.com/rustdesk/rustdesk/master/res/strategy.py (Pro version >= 1.7.2)

Example: https://github.com/rustdesk/rustdesk/pull/13453

- Device group: https://raw.githubusercontent.com/rustdesk/rustdesk/master/res/device-groups.py (Pro version >= 1.7.2)

Example: https://github.com/rustdesk/rustdesk/pull/13453

- User group: https://raw.githubusercontent.com/rustdesk/rustdesk/master/res/user-groups.py (Pro version >= 1.7.2)

Example: https://github.com/rustdesk/rustdesk/pull/13453

https://github.com/rustdesk/rustdesk-server-pro/issues/833#issuecomment-3588117836


# Delete devices with API

https://github.com/rustdesk/rustdesk-server-pro/discussions/182#discussioncomment-9082528

# Android - Restart Screen Capture service on boot 

https://github.com/rustdesk/rustdesk/discussions/1330

or

https://www.reddit.com/r/AnyDesk/comments/14m054k/comment/m0h4y8y/?utm_source=share&utm_medium=web3x&utm_name=web3xcss&utm_term=1&utm_content=share_button

# Android "Start on boot" and limitations

Per our investigation, we cannot enable this without doing it manually. See: https://github.com/rustdesk/rustdesk-server-pro/discussions/654#discussioncomment-14636036 or you have to start the service with MDM.

More related discussions:

https://github.com/rustdesk/rustdesk/issues/3533#issuecomment-1490065448
https://github.com/rustdesk/rustdesk/pull/3425#issuecomment-1606196384
https://github.com/rustdesk/rustdesk/discussions/1330
https://github.com/rustdesk/rustdesk/wiki/FAQ#impossible-to-get-android-input-permission

root

https://github.com/rustdesk/rustdesk/issues/3533#issuecomment-1490226898

# Android 13 / 14 Input Controll is Restricted by Android due to "Security reasons"

https://github.com/rustdesk/rustdesk/discussions/6241

How to remember this.
`adb shell appops set com.carriez.flutter_hbb PROJECT_MEDIA allow`
https://github.com/rustdesk/rustdesk/discussions/6241#discussioncomment-10262867

# `Unable to open` macOS App

If your `app` file is transfered from telegram or some other tools, the metadata might be changed by these tool.

https://github.com/rustdesk/rustdesk/discussions/8593

# Deploy on macOS (permission configuration)

https://github.com/rustdesk/rustdesk/wiki/macOS-Auto%E2%80%90Start-Service-Setup-(for-Remote---MDM-Deployment)

https://github.com/rustdesk/rustdesk/discussions/7762

# `Unlock security settings` not work on some Linux

https://github.com/rustdesk/rustdesk/issues/2756#issuecomment-2294775234

# Proxy for `Pro` server

Add proxy support for license verification (also apply to [custom client generator and oidc](https://github.com/rustdesk/rustdesk-server-pro/discussions/301)) in case you can not access internet directly

e.g. `proxy=http://username:password@example.com:8080 ./hbbs`

you can also add `proxy=http://username:password@example.com:8080` to .env file under working directory (where you can see `id_ed25519 / db.sqlite3` files)

About how to set up http proxy server, please check https://github.com/rustdesk/rustdesk/wiki/Set-up-http-proxy-server

# How often does `Pro` check license?

It pings rustdesk.com on port 443 (outbound) daily. If the ping fails, it retries every minute until it succeeds or until 7 days have passed.



# Unable to Validate License (Failed to update license)

Please go to "Settings" -> "License" page on web console, then click on "Edit" and "Ok", you will see the license validation error.

- Case 1:

![image](https://github.com/user-attachments/assets/3110c6d6-8dab-40ff-886e-b5c40b68e3aa)

User 1: 
Google etc can be accessed.
The final reason is related to the user's cloud provider.
> It was a problem with our cloud provider.
> It was not a DNS problem.
> I believe it was something with international routes because Rustdesk site (currently hosted at address 45.76.181.120) was not the only host we couldn't reach from our server.
>
> If you're running with Docker, please confirm that `nslookup rustdesk.com` works on your host server. If it works on the host, restarting the Docker container will likely resolve the issue.
>
> You can run command in the container like this, `docker exec -it hbbs sh -c "nslookup rustdesk.com"`

User 2:
> I forgot that on the host vlan there was geoblocking active on the firewall. I whitelisted the ip address and now it's working.

User 3:
> Thanks to the URL (`https://rustdesk.com/api/lic/license/check`), I found the block in my firewall.

- Case 2: 

![image](https://github.com/user-attachments/assets/3304b108-48b8-49ef-9a7b-6a0fa459c087)

> User: It’s a company network, those servers all are in different vlans. When I point my browser to the link, it works.
>
> RustDesk: We can not figure out what blocks `rustdesk.com` on the company server. The user moved the server to an external network for activation.

- Case 3:

If you run container (Docker etc), there might be DNS problem with container.

You can try set dns server manually, https://github.com/rustdesk/rustdesk-server-pro/issues/136#issuecomment-1778846563.

Here is a related reddit topic: https://www.reddit.com/r/docker/comments/1b0q9vd/set_dns_for_docker_container/

> Many clients fixed this issue by restarting the server.

- Case 4-1:
Some users encountered TLS issue on server (especially on Windows server, I would suggest you switch to Linux server), you need to [update CA root certificates](https://www.google.com/search?q=how+to+update+update+CA+root+certificates+on+server&oq=how+to+update+update++CA+root+certificates+on+server&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIKCAEQABiABBiiBDIKCAIQABiiBBiJBTIKCAMQABiiBBiJBTIKCAQQABiiBBiJBdIBCDg3MzRqMGo5qAIAsAIA&sourceid=chrome&ie=UTF-8) on your server.

```
C:\Windows\system32>curl -X POST https://rustdesk.com/api/lic/license/check -H "Content-Type: application/json" -d "{}"

curl: (60) schannel: SEC_E_UNTRUSTED_ROOT (0x80090325) - The certificate chain was issued by an authority that is not trusted.
```

- case 4-2:

![image](https://github.com/user-attachments/assets/3a183d8a-3d92-4f70-9603-08b894aeda65)

> I think my Firewall don't like something on your certificate; I'm adding an exception for the domain rustdesk.com
> 
> We also had the problem on the rustdesk website.

- case 4-3:

> Failed to update license: network error: reqwest::Error { kind: Request, url: "https://rustdesk.com/api/lic/license/check", source: hyper_util::client::legacy::Error(Connect, Ssl(Error { code: ErrorCode(1), cause: Some(Ssl(ErrorStack([Error { code: 167772294, library: "SSL routines", function: "tls_post_process_server_certificate", reason: "certificate verify failed", file: "../ssl/statem/statem_clnt.c", line: 1883 }]))) }, X509VerifyResult { code: 19, error: "self-signed certificate in certificate chain" })) }
>
> And my ca-certificates is already the newest version (20230311+deb12u1).
>
> curl -X POST https://rustdesk.com/api/lic/license/check -H "Content-Type: application/json" -d "{}"
> 
> curl: (60) SSL certificate problem: self-signed certificate in certificate chain More details here: https://curl.se/docs/sslcerts.html curl failed to verify the legitimacy of the server and therefore could not establish a secure connection to it. To learn more about this situation and how to fix it, please visit the web page mentioned above.
> 
> Cause:
> > the issue was coming from our Fortinet firewall.

- Case 5:

It was tailscale needing reauthentication on the debian VPS.  Because it's 100.100.100.100 magic dns was first in the dns list it kept failing before it tried the regular dns.  Disabled the need to reauthenticate that node and problem solved. 

- Case 6: 

> You can close my ticket. It was my firewall blocking the license server IP.

- Case 7:

> License is invalid (StatusCode 10002)
>
> It is because your run hbbs with `-m` argument, please remove it.

<img width="794" height="86" alt="fe1c97f7-f8a6-4637-a126-dd719de4f8de" src="https://github.com/user-attachments/assets/829bdc5d-545f-47a2-a204-60949f6a1dbf" />

 

# Hide connection popup (cm) and hide tray

https://github.com/rustdesk/rustdesk/discussions/6008#discussioncomment-7268951

 https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#hide-tray

# Set up http proxy

https://github.com/rustdesk/rustdesk/wiki/Set-up-http-proxy-server

# Mouse is blue circle sometimes when there is no physical mouse sometimes

https://github.com/rustdesk/rustdesk/discussions/4945

https://github.com/rustdesk/rustdesk/issues/9274

https://github.com/rustdesk/rustdesk/issues/672#issuecomment-1146668238

# Feature request policy of Pro

Yes, we prioritize feature requests from our current `Pro` users, but not from potential users. We cannot guarantee a 100% commitment, but we will try our best especially for some common requests. Please submit your feature request on https://github.com/rustdesk/rustdesk-server-pro/discussions/new?category=feature-request

# Feature request policy of OSS

We might change your FR to general (for those, we totally disagree) or idea (for those, we do not consider for the time being, but might look back sometime) category if we do not agree with your requirement. Please do not try to convince us. We know all requests are the most important for you, but sorry, it is only for you, we have our concerns. We do not attempt to convince you, so please do not convince us either.

# Where is `Settings`?

![image](https://github.com/user-attachments/assets/a12eac00-66a9-4b42-bb29-ad9f05117eb4)

# How to change codec?

![image](https://github.com/user-attachments/assets/d76b89ee-9f67-4870-ac3d-cb0398d68d3c)

# Required ports for client

https://github.com/rustdesk/rustdesk-server-pro/discussions/389

# Delete devices with API

https://github.com/rustdesk/rustdesk-server-pro/discussions/182#discussioncomment-9082528

# 2FA always fail

Please ensure the time on the server is not out of sync, set the correct time accordingly.

![image](https://github.com/user-attachments/assets/328c8987-89dd-4b4d-a93e-620df7b68a4d)

# The connection is not allowed. You have not logged in or your login session has expired

https://github.com/rustdesk/rustdesk-server-pro/discussions/414#discussioncomment-10911439

# You have no permission to access the remote device.

![image](https://github.com/user-attachments/assets/84549a80-077d-4750-ae49-09e3c05326c3)

Please check your ACL carefully https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/permissions/.

A user can access the remote device if any below one:
- The device is assigned to the same user, or to another user within the same user group (if `Allow connections within group` is enabled), or to a user in another group that has been granted `cross-group connection` permissions.
- The login user has the permission to access the device's device group
- The login user's user group has the permission to access the device's device group

If the remote device is not assigned to any user or device group, login is not required, unless you enable the options below on the web console under `Settings` → `Others`.

![image](https://github.com/user-attachments/assets/510492e3-1c93-496d-a877-08be05880c14)

![image](https://github.com/user-attachments/assets/298ff39c-f7bd-4587-b663-c4eebdbb27b0)

If you do not ensure it, please send below screenshots to us.

- The remote device on `Devices` page on web console.
- The login user (controlling side) on `Users` page on web console
- The device group (the remote device is assigned to if the device does have device gorup) on `Groups` -> `Device Groups` page.
- The user group (the login user is assigned to if the user has user group) on `Groups` -> `User Groups` page.

# The connection is not allowed, the remote device is disabled

You need to [upgrade your plan](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/license/#renewupgrade-license) for more devices, or https://github.com/rustdesk/rustdesk-server-pro/discussions/182

Do not forget to [refresh your license](https://github.com/rustdesk/rustdesk/wiki/FAQ#refresh-license) after upgrade is done.

Then you need to re-enable these devices from the devices page on web console manually.

![image](https://github.com/user-attachments/assets/b21d9fae-f3d2-4e42-b1d8-9611d7fdba51)


# URI / UNI link
https://github.com/rustdesk/rustdesk/issues/616#issuecomment-1837468064

# Command-line

For the desktop client on Windows, macOS, and Linux. Use `rustdesk <command>` with one primary command per invocation. Availability depends on the client version, platform, and custom-client policy.

**Admin** means an installed client and administrator/root privileges are required.

On Windows, append `| more` to display command output in the terminal.

* **Connections**

Connection commands open the corresponding interface. The remote device must support and permit the requested session type.

| Command | Description |
| --- | --- |
| `--connect <target>` | Open a remote desktop session. |
| `--play <target>` | Alias for `--connect`. |
| `--file-transfer <target>` | Open a file transfer session. |
| `--view-camera <target>` | View the remote camera. |
| `--terminal <target>` | Open a remote terminal. |
| `--terminal-admin <target>` | Request a remote terminal with administrator privileges. |
| `--port-forward <target>` | Open TCP tunneling. |
| `--rdp <target>` | Connect through an RDP tunnel; automatic client launch uses Windows `mstsc`. |

A target can be a RustDesk ID or an IP address with an optional port. Direct IP connections require direct IP access to be enabled on the remote device.

Options used with connection commands:

| Option | Description |
| --- | --- |
| `--password <password>` | Supply the remote connection password. |
| `--relay` | Force a relay connection. |
| `--request-approval` | Request remote approval; overrides `--password`. |

URI / Uni Link: [FAQ](https://github.com/rustdesk/rustdesk/wiki/FAQ#uri--uni-link).

* **Configuration, passwords, and ID**

| Command | Admin | Description |
| --- | --- | --- |
| `--config <string>` | Yes | See [server configuration](https://rustdesk.com/docs/en/self-host/client-configuration/#6-use-command-line---config). |
| `--option <name>` | Yes | Print a setting's value. |
| `--option <name> <value>` | Yes | Set a setting; an empty value clears the saved override. |
| `--get-id` | No | Print the local RustDesk ID. |
| `--set-id <id>` | Yes | Change the local ID, subject to server validation. |
| `--password <password>` | Yes | Set the local permanent password when used without a connection command. |
| `--set-unlock-pin <pin>` | Yes | Set the local settings unlock PIN. |

Common option names are `custom-rendezvous-server`, `relay-server`, `api-server`, and `key`.

`--option` manages main settings, not per-peer or local UI preferences. Boolean options commonly use `Y` / `N`; defaults vary. Custom-client policy may restrict changes.

* **Installation**

Installation and removal require appropriate system privileges.

| Command | Platform | Description |
| --- | --- | --- |
| `--install` | Windows | Open the installation interface. |
| `--silent-install` | Windows | See [install/upgrade from the command line](https://github.com/rustdesk/rustdesk/wiki/FAQ#installupgrade-from-command-line-on-windows). Add `printer=1` to include remote printer installation, or `printer=0` to skip it. |
| `--uninstall` | Windows | Run the uninstall flow. |

# The main interface cannot be displayed when using multiple monitors

- Try modify %APPDATA%\RustDesk\config\RustDesk_local.toml by removing the line starting with wm_Main.
- Or press `windows key + shift + left/right`

https://github.com/rustdesk/rustdesk/issues/6223#issuecomment-1945512879

# How to use RDP via tcp tunneling (port forward) ?

Please make sure the RDP service is turned on on your controlled side. The Windows RDP service is not available on Windows Home edition; you need Windows Pro edition.

If both sides are Windows, you can see a `RDP` shortcut as below.

![image](https://github.com/user-attachments/assets/be53c4b4-e8c2-4a88-a169-67dcbc03f51b)

Otherwise, please follow below: 

- Start `tcp tunneling` first.

![image](https://github.com/user-attachments/assets/2fefcd36-9ef0-43fc-b8b6-4656f0685464)

- Create a port forward

![image](https://github.com/user-attachments/assets/8538b37a-7891-41f5-8194-7847803adfa0)

- Now, you can connect to RDP via `localhost:1234`.

# What is the callback / client id / secret of Azure in Pro?

The callback is the public URL of the API so `https://[yourservername]/api/oidc/callback` as long as you setup https and a public URL.  The Client ID and secret are part of the Azure application setup steps in [the instructions](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/oidc/azure/)

# OIDC, common login error "failed to request the auth url" 

https://github.com/rustdesk/rustdesk-server-pro/discussions/477

# What are managed devices / Login users / concurrent connections in `Pro`?

## Managed devices
All devices connected to the server (aka you want to connect) are counted. The server does not know the device will be accessed once or many time, it also does not know the device is attended or unattended. These devices are displayed on the `Devices` page of the `web console`. **Excessive devices will be disabled** (you can not remote access a disabled device), you can not access these excessive devices remotely. The number of managed devices on the plan is also the maximum number of items allowed in one address book.

![image](https://github.com/user-attachments/assets/0289d1a6-a66a-420e-908f-195fb2a98f53)

> Controlling vs. Controlled Devices: If a machine is connected to our self-hosted server via the custom client, but its sole purpose is to act as a Controlling Device (the initiator, used by a reseller/technician) to access other endpoints, is that controlling machine counted as a "Managed Device" simply because it is connected to the server? Or does "Managed Device" only count the endpoints that are the targets of a remote session (i.e., the client machines being managed)?

You can create outgoing only custom client, it will not be counted.

> User: I’d like clarification on the client and connection limits. One plan mentions “10 clients,” but also states that it supports “up to 100 connections.” Could you explain how these limits work in practice? For example, does the “10 clients” limit mean I can only install or register the software on 10 devices total, even though up to 100 simultaneous or total connections are allowed?
>
> RustDesk: Your understanding is incorrect. You can manage up to 100 devices. We do not limit concurrent connections. While the plan includes only 10 user accounts, those accounts can be shared among many users. For example, 1,000 users could share the 10 accounts and connect to the 100 devices simultaneously.


## Login users
Login users, the number of accounts from your team can log into the web console and the RustDesk client. The team administrator can assign different ACLs to each user. These users are displayed on the `Users` page of the `web console`. [`Access control`](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/permissions/) and shared address books are designed on individual users and user groups. One user can log in to multiple devices.

![image](https://github.com/user-attachments/assets/b0f95215-b6ed-4af2-bc2e-c8dce53b4b28)

You need to log in to the RustDesk client first to access address books and permission-enabled devices.

![image](https://github.com/user-attachments/assets/189e6c73-eaef-40e0-bba8-fed3db1f758b)

> If a single technician (a unique human/account) installs and uses the client on multiple machines (e.g., their work PC and a laptop) to initiate remote sessions, does this count as one "Login User" or multiple "Login Users"? This distinction is crucial as this is the metric tied to the $1 per additional user cost.


A single technician is always counted as one Login User, regardless of how many devices they install the client on or use to start remote sessions. You only need to create one user account for that technician in the system. Multiple technicians can even share the same login credentials if desired—doing so still counts as one Login User in the license.The "User" concept exists primarily for Access Control Lists (ACL)—to define which technicians may access which remote devices. If you do not require granular access control (i.e., all technicians can access all machines), you do not need multiple user accounts at all. A single admin user is sufficient.

## Concurrent connections
It's the same as the so called channels with teamviewer. Here is how TeamViewer defines concurrent connections: it is the number of individual users who can make outgoing connections simultaneously. You can also call it channel, in the same channel, unlimited sessions are allowed. 

For example, on one machine A, you can connect to machine 1, 2, 3, etc., at the same time without limitation. Each outgoing connection in this case is a session, and all of these sessions together are called one channel; unlimited concurrent outgoing sessions are allowed on one machine or in one channel. However, you cannot establish new connections from B to machine 1, 2, 3 while there is an outgoing connection on A at the same time if your license allows only one concurrent connection.

A connects to machine 1, 2, 3 at the same time, it is one channel, one current connection is ok.

A，B, C connect to machine 1 at the same time, it is 3 channels, 3 concurrent connections are required.

> Tech 1: connects to PC A and B
>
> Tech 2: connects to PC C
>
> Tech 3: connects to PC D, E, and F
>
> Tech 4: connects to PC G

You need 4 concurrent connections for the above case.

https://community.teamviewer.com/English/discussion/10470/the-maximum-number-of-your-concurrent-teamviewer-sessions-has-been-reached

# Concerned about managed devices and quick support

https://github.com/rustdesk/rustdesk/wiki/FAQ#does-the-product-have-an-agent-that-can-only-receive-connection-similar-to-teamviewer-host

https://github.com/rustdesk/rustdesk/wiki/FAQ#managed-devices

https://github.com/rustdesk/rustdesk/wiki/FAQ#what-about-casual-support-cases-for-pro

https://github.com/rustdesk/rustdesk/wiki/FAQ#custom2-license-has-limited-connections-but-custom-license-has-unlimited

# Custom2 license has limited connections, but custom license has unlimited

Though custom license has unlimited connections, but it has limited devices, excessive devices will be disabled. Though custom2 has limited connections, but excessive devices won't be disabled, though they can not be assigned to users and no permission control, they can still be accessible, this is ok for casual/one-time/quick/ad-hoc support scenario.

# Does the product have an agent that can only receive connection similar to TeamViewer host?

Yes, we provide quick support clients (you do not have to install it) which receive connection only.

https://github.com/rustdesk/rustdesk/discussions/8981

# What about casual support cases for Pro?
We provide a new [solution (license model)](https://github.com/rustdesk/rustdesk-server-pro/discussions/182#discussioncomment-10083053) for your case.

[Excessive devices](https://github.com/rustdesk/rustdesk/wiki/FAQ#managed-devices) in this new license model will not be disabled automatically; however, we have introduced a limit on the number of [concurrent connections](https://github.com/rustdesk/rustdesk/wiki/FAQ#concurrent-connections). Excessive devices cannot be assigned to users or device groups. Additionally, the maximum number of devices that can be included in a single address book is restricted by the total number of managed devices allowed under your license.

The new license model: https://rustdesk.com/pricing#custom2

You can also upgrade to this model in https://rustdesk.com/self-host/account by following https://github.com/rustdesk/rustdesk-server-pro/discussions/182#discussioncomment-10335560

# License models

We have two license models.

The first one is in our pricing page, [rustdesk.com/pricing](http://rustdesk.com/pricing), it does not limit number of concurrent connections, but limit number of devices strictly, excessive devices will be disabled. All devices (including devices receiving connections only, e.g. quick support client) will be counted no matter it is accessed once or everyday, the server itself does know how often it will be accessed. About the definition of users and devices, please check here, https://github.com/rustdesk/rustdesk/wiki/FAQ#what-are-managed-devices--login-users--concurrent-connections-in-pro

The second one is here, https://github.com/rustdesk/rustdesk/wiki/FAQ#what-about-casual-support-cases-for-pro, we call it `custom2`, it does not limit devices strictly, but limit [number of concurrent connections](https://github.com/rustdesk/rustdesk/wiki/FAQ#concurrent-connections), which is mainly designed for casual / quick support use case. In this licensing model, only devices that are assigned to users or device groups count toward your managed device quota. The licensed device limit also restricts the maximum number of devices that can be added to a single address book.

# Security Information

https://github.com/rustdesk/rustdesk/discussions/9835

# Docker SSL/TLS problem
> User: We are using docker compose and after a reboot of Rustdesk the console is displaying “License is not verified yet”. License key hasn’t changed since installation and editing it gives us error below :
![image](https://github.com/user-attachments/assets/ecaf5bd7-35a3-44ac-afac-0d584f707ce1)

> RustDesk: It seems your docker container has ssl certificate problem, I would suggest you run with native package on the host with out container, or build a new container. about license migrate please: https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/license/#invoices-license-retrieval-and-migration

> User: Thanks, we’ve been able to resolve the issue and the server seems to be working without problem now.
 
# Bind RootCAs (SSL/TLS) of host to Docker container
https://github.com/rustdesk/rustdesk-server-pro/issues/99#issuecomment-2674522210

# Windows 10 opens the software with a white screen and no content (monitor/display turned off)
https://github.com/rustdesk/rustdesk/discussions/10344

# Windows connect to specific Session
https://github.com/rustdesk/rustdesk/discussions/2095

# Connection note
![image](https://github.com/user-attachments/assets/a1df58ed-3c14-48cd-8be5-b3f7f822e553)
![image](https://github.com/user-attachments/assets/3fab0532-ac0d-4a9c-a7b9-6c11e38b57b4)

# Business name and VAT etc in the invoice
Please turn on the "I'm purchasing as a business" option in the payment page as below first, then you can fill in your business details including VAT etc.
![image](https://github.com/user-attachments/assets/e8403a2d-9a8a-4849-a06b-0c13dc758277)

# Migrate self-hosting OSS version to Pro

https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/installscript/#convert-from-open-source

# Renew / upgrade license
Please follow [this link](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/license/#renewupgrade-license) to renew or upgrade (if you want more users and devices) your license.

It won't generate new license key, it will renew / upgrade your current license.

The upgrade will also extend your license expiry to a full year, so you will see the charge higher than your expectation, it is not a bug, and the calculation is correct. Why do we do this? Imagine you only have one day left before your license expires. Upgrading a license with just one day remaining doesn't make much sense. Therefore, for simplicity, we extend it to a full year regardless of how many days are left.

After making the payment, please refresh the license [as below](https://github.com/rustdesk/rustdesk/wiki/FAQ#refresh-license) to activate it.

# Is it over charge in upgrade?

> User: We needed to add 100 additional client licenses and were charged $500, pay all at once. It should have been 0.1 * 100 * 12 = $120.  We need to be refunded the difference.
> 
> RustDesk: The license expiry date is extended to a full year, as explained [here](https://github.com/rustdesk/rustdesk/wiki/FAQ#renew--upgrade-license). The current date is August 14, 2025. Your existing license covers 10 users and 800 devices, with an expiry date of March 12, 2026. You are upgrading the license by adding 100 devices, and the license is extended for a full year, so the new expiry date is August 14, 2026. The charge is divided into two parts:
> - Part 1: The cost for the new 100 devices for 12 months is calculated as: 0.1 * 100 * 12 = 120 USD
> - Part 2: The cost for extending the existing 10 users + 800 devices for an additional 5 months (from March 12, 2026, to August 14, 2026) is calculated as: (1 * 10 + 0.1 * 800) * 5 = 450 USD
>
> Total charge: Approximately $570 USD.

# Refresh license
After payment, you need to proceed to the web console to activate it manually as below. Just click on Edit, then OK, no need to edit anything, because your license key remains the same.

![image](https://github.com/user-attachments/assets/7f2e6ded-881e-4ac8-b446-e7c132f29a63)

# SSL/TLS/HTTPS setup with NGINX
https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#set-up-https-for-web-console-manually

This video tutorial https://www.youtube.com/watch?v=MclmfYR3frk also covers this.

# SSL/TLS/HTTPS setup with Caddy

Please choose to use NGINX first since our support does not know Caddy, but here is an example from contributors.

https://github.com/tommyvange/RustDeskPro-WSS


# How to install an SSL certificate on a NGINX server

https://www.ssls.com/knowledgebase/how-to-install-an-ssl-certificate-on-a-nginx-server/

# SSL/TLS/HTTPS setup with Traefik
Please choose to use NGINX first since our support does not know Traefik, but here is an example from contributors.

https://gist.github.com/alpsware/dba8debc1ac1099e0054ea03c70418bb

# Can I use my own SSL certificate?

Yes, https://github.com/rustdesk/rustdesk-server-pro/discussions/911#discussioncomment-15941376

# Migrate license to another machine
The license can only be used on one machine, but you can migrate it to another machine if current machine gets down, https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/license/#invoices-license-retrieval-and-migration


# Reset password/email verification / 2fa verification in Pro of web console
https://github.com/rustdesk/rustdesk-server-pro/discussions/183

# Assign address book

- Manually in web console or rustdesk client

- Preset in the custom client

https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#preset-address-book-name--preset-address-book-tag

- Via command line

https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/console/#assign-device-usersgroupsstrategiesdevicegroup-to-devices

# Assign group

- Manually in web console

- Preset in the custom client 

https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#preset-user-name--preset-strategy-name--preset-device-group-name

- Via command line

https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/console/#assign-device-usersgroupsstrategiesdevicegroup-to-devices


# How can we set up a client with a fixed password for unattended access?

- Method 1

![image](https://github.com/user-attachments/assets/3ab16446-6d94-4fbb-851b-d2292ef4cf20)

Please also make sure the following options are configured:

* `Accept sessions via both` or `Accept sessions via password`
* `Use both passwords` or `Use permanent password`

- Method 2

You can preset password with custom client. We do not support password-less access yet, but you can share passwords easily with shared address books. If you want to disable random (one-time) password and hide popup, please follow [this](https://github.com/rustdesk/rustdesk/wiki/FAQ#hide-connection-popup). You can also set [advanced option](https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#verification-method) to disable random password.

![image](https://github.com/user-attachments/assets/f8234ce1-f09c-4b49-b98f-0d08165bb319)

You can preconfigure these options in Override Settings:

* `approve-mode=password-click` or `approve-mode=password`
* `verification-method=use-both-passwords` or `verification-method=use-permanent-password`

- Method 3

You can also set password from command line `rustdesk.exe --password <password>`.

# How can we set up attended access?

Attended access requires the user on the controlled side to manually accept the connection request.

## On the controlled side

Go to `Settings` -> `Security` and select one of the following options:

* `Accept sessions via both`
* `Accept sessions via click`

You can also preconfigure the approval mode in `Override Settings` when generating a custom client:

* `approve-mode=password-click` — Accept sessions via both
* `approve-mode=click` — Accept sessions via click

## On the control side

Select `Request approval` -> `Connect` from either the connection drop-down menu or the device card menu, as shown below.

<img width="496" height="328" alt="request-approval-1" src="https://github.com/user-attachments/assets/69ab9e36-3258-4ebe-9b43-fb36f3c40238" />

<img width="492" height="348" alt="request-approval-2" src="https://github.com/user-attachments/assets/5099e0b1-e006-44ac-97ce-6b35d8a850c6" />

When using `Request approval`, the control side does not send a password for authentication, even if a password has already been saved for the remote device. This requires the controlled side to allow click-based approval (`Accept sessions via both` or `Accept sessions via click`).

# Easy access mode
We do not have password-less easy access mode for the time being yet. But you can implement it via preset permanent password in custom client on controlled side.

Currently, we do not support changing preset permanent password in strategy, here is an [open discussion](https://www.reddit.com/r/rustdesk/comments/1bqg7p8/device_password_management/) about this.

![image](https://github.com/user-attachments/assets/ba12eb33-2a5c-4785-8a04-bedce17e369b)

Then on the controlling side, you can use [default-connect-password option](https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#default-connect-password)

Or use preset password (also for controlling, not for being controlled) in address book and share in your team.

![image](https://github.com/user-attachments/assets/04c64a70-4fd0-4cd8-8454-a7e31bb46b72)

Or use the address book level preset password.

![image](https://github.com/user-attachments/assets/962deec5-e919-4a00-9a82-e463874d96e0)

# RustDesk Service does not start automatically
> User: When I start either the RustDesk Custom Client or the normal Client, I have to manually start the RustDesk Service every time. `"C:\Program Files\RustDesk-Persch\rustdesk-persch.exe" --install-service`. Is there a better workaround available?

> RustDesk team: I noticed from your `rustdesk.exe --silent-install 1` log, you triggered this. Have you ever stopped the service manually before on the rustdesk client?

![image](https://github.com/user-attachments/assets/80f74fa4-4c67-46d4-bc46-ca13e883743e)


> User: Yes, I stopped the service via the tray icon in Windows. My mistake! The problem is solved. Sorry for taking up your time.
> So I had to completely uninstall my previous installation of Rustdesk (delete all hidden files in AppData etc).

# Key mismatch

This occurs when the `ID/Relay Server` `key` (it is not the `license key`) under `Settings` -> `Network` in the RustDesk client does not match the `public key` found in the `Setting` -> `Key` section of the RustDesk Pro web console (or you can check the `ed_id25519.pub` file on server side).

![image](https://github.com/user-attachments/assets/ebe98088-7f6f-4814-8003-a0b7365b17dc)

There are some cases which might help you.

https://www.reddit.com/r/rustdesk/search/?q=key+mismatch&cId=9300c8dc-ab3b-47dd-b6da-354611a649d7&iId=7816df66-cb99-47aa-bd6a-46c427c5b3a2

Please confirm the key is correct first, https://rustdesk.com/docs/en/self-host/client-configuration/#2-manual-config

Please make sure there is only one `rustdesk server` (or one `hbbs` process) running especially you change from OSS to Pro.

Please run `ps aux | grep hbbs` to ensure there is one `hbbs` process (case 1), and confirm there is not another machine running another rustdesk server (case 2).

Case 1:

> we confirmed with the client about the public key again, it is correct, but they still have key mismtach error. then we connect to their server with our client, we got key mismatch sometimes, and sometime not. The reason is they are running two rustdesk server processes.

Case 2:

> > Alright. Sorry. My mistake. This was me. I forgot I already had a local non licensed version of rustdesk server running on my own server in my office. It wasn't being used by any clients, but it seems like it was causing issues with connections and the discovery
 of my licensed server i have running on Digital Ocean. I shut it down on my local server, and things started working.
>
> < But why this one has key mismatch? it connect to your digit ocean rather than your free one.
>
> > Yup! It's weird. I even confirmed the keys were the correct on all machines in the network settings. But as soon as I shut down the local server running on my network, the devices in my digital ocean server populated with the clients I installed and I was able to connect to the device that was giving the key error. Not sure if it's a big you need to investigate?

Case 3:

> As you correctly pointed out, the problem was caused by two hbbs processes running simultaneously – one via Docker and one started manually via systemd. This led to a port conflict and ultimately resulted in the clients receiving the “keys do not match” error.

Case 4:

> I already host another new console with fresh, thanks. The issue is my docker-compose.yml not configure properly, so the db.sqlite3, d_ed25519 and id_ed25519.pub (keys) was not keep in /data, it keep somewhere like temporary folder, every time restart docker, the db.sqlite3 was regenerated.

Case 5:

> The entered key is incorrect because the trailing `=` character is missing.

# RustDesk Service service terminated unexpectedly

https://github.com/rustdesk/rustdesk/discussions/11006

# Can not delete devices on web console
You can delete a device only when it is offline and disabled. If the device is always online, you cannot delete it because it will reconnect and appear online again after deletion. In such cases, you can only disable it. A disabled device has the same effect as a deleted one—it becomes inaccessible and does not continues to occupy a slot in your license's device limit.

# Steps to create custom clients

https://github.com/rustdesk/rustdesk/discussions/8981#discussioncomment-10277642

# Unknown custom clients downloads and executions

Its AV doing cloud heuristics https://www.reddit.com/r/atera/comments/ckay22/random_computers_showing_up_in_device_list/

Happens with almost every remote system

https://github.com/rustdesk/rustdesk-server-pro/discussions/307#discussioncomment-12525863

https://github.com/rustdesk/rustdesk-server-pro/issues/312

If you want to [disable default automatical registration](https://rustdesk.com/docs/en/self-host/client-deployment/#explicit-deployment-for-new-devices), please turn on `Settings` -> `Others` -> `Require deployment for new devices`. 

If you want authentication before allowing a device to register, please turn on `Settings` -> `Others` -> `Disable new devices` on web console.

# AV false report about the custom clients.

Could you confirm if the exe is code-signed. Sometiems, the signing may fail when you build custom client. You can try to build a new one. If it is code signed, there is really nothing we can do, it is totally out of our control. Our public download alos has this problem for some AV vendors, we have to report false positive to AV vendors one by one for every new version.

# The new icon for my custom client does not take effect on Windows after I change it.

```
cd %localappdata%\microsoft\windows\explorer
del iconcache*
taskkill /F /IM explorer.exe & start explorer
```

# When can we get latest custom client version after public release?

Here is a discussion regarding this, https://github.com/rustdesk/rustdesk-server-pro/discussions/463#discussioncomment-11416450

So we always upgrade custom client to newest version later, No ETA yet, but we will try our best. When it is ready, we will notify on https://github.com/rustdesk/rustdesk-server-pro/discussions


# Custom Client build / creation failures

- Case 1: 
Fails with error 403 https://github.com/rustdesk/rustdesk-server-pro/discussions/572

- Case 2:
> User: I see "Build timeout" error
> 
> RustDesk: Could you try again then when you see this?
>
> User: After long time waiting it is the same.
> 
> RustDesk: It is quite strange, I can see your build is successful on our side. But you failed to query the status. Could you try to build a macOS custom client? If the same issue?
>
> User: It is now ok in another browser and device.
>
> Conclusion: it seems `React` does not work well on some browsers. Refresing browser might also skip "Build timeout" error for this case.

- Case 3:
> User: I proceeded as suggested (remove both requests and recreated one). But it stays as "queued" for almost one hour.
> <img width="974" height="293" alt="1aebaa45-3aab-4d73-b6ed-febae121936b" src="https://github.com/user-attachments/assets/48c51ce6-1691-42d7-b667-4af7cf3ea9f7" />
>
> User: We found the issue and solved it. You can close this case.
>
> RustDesk: Could you let me know the reason?
>
> User: The VM is configured behind a proxy but the container was not configured to use the proxy.

- Case 4:

The [proxy](https://github.com/rustdesk/rustdesk/wiki/FAQ#proxy-for-pro-server) is not set correctly. If you run rustdesk service with systemd service, please set it in rustdesk-hbbs service. e.g.

```
#!/usr/bin/env bash
set -e

PROXY_HOST="proxy.xxx.local"
PROXY_PORT="8080"

sudo mkdir -p /etc/systemd/system/rustdesk-hbbs.service.d

cat <<EOF | sudo tee /etc/systemd/system/rustdesk-hbbs.service.d/proxy.conf >/dev/null
[Service]
Environment="proxy=http://${PROXY_HOST}:${PROXY_PORT}"
EOF

sudo systemctl daemon-reload
sudo systemctl restart rustdesk-hbbs.service
sudo systemctl show rustdesk-hbbs.service | grep -i Environment
sudo systemctl status rustdesk-hbbs.service --no-pager -l
```


# Showing multiple remote minotors as individual windows
https://x.com/rustdesk/status/1714199082640581039

# Need to set license everyting after restarting container

[you HAVE to use network_mode: "host" to ensure licensing persists](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/installscript/docker/#:~:text=HAVE%20to%20use-,network_mode,-%3A%20%22host%22%20to)

![image](https://github.com/user-attachments/assets/616d31eb-a3cc-4e47-9e68-373404e60933)


# Open connection in new window rather than tab
![image](https://github.com/user-attachments/assets/5aacd546-7eb9-43a4-b3a8-28bc4301135a)

or turn off below

![image](https://github.com/user-attachments/assets/243637fa-7008-440b-91af-ed16f21687eb)

# Desktop crash after a few minutes
Try turn off hardware codec please. https://www.reddit.com/r/rustdesk/comments/1h3z7fj/desktop_crash_after_a_few_minutes/

# Panicked at `library/std/src/sys/pal/unix/time.rs` when running `hbbs` / `hbbr` in container

Add below
```
privileged: true
    cap_add:
      - SYS_TIME
```
into the config for both `hbbr` & `hbbs`.

# Update button is missing

Try renaming the exe file to rustdesk-install.exe and run that. It should open up the install dialog.

# LDAP integration

- Scope

> I have a quick question regarding the LDAP integration. I've completed the configuration, and when I click 'OK', I receive a message confirming that the setup was successful.

![image](https://github.com/user-attachments/assets/7e2cba52-77a3-41fa-a80a-c61f4858286f)

> However, when we attempt to log in with an Active Directory user on the RustDesk client, the authentication fails with an 'incorrect credentials' error. We've tested this with multiple AD accounts, but the issue persists.

<img width="408" alt="image" src="https://github.com/user-attachments/assets/e623b373-7009-4444-9eb3-52e819196e3a" />

Solution: Please change scope from one to sub.

<img width="572" alt="image" src="https://github.com/user-attachments/assets/b2ac168d-5bb5-4afc-a24f-65e63828a6fc" />

- Username Attribute

> I got "I/O error: User not found" error when using some user names
>
> The issue was caused by the LDAP configuration missing the correct `Username Attribute`. As a result, we were only able to log in using the display name instead of the sAMAccountName.
>
![image](https://github.com/user-attachments/assets/11c107df-16e8-4356-b347-af35c576e6ee)
>
> It happened to work for the "cc" account because the display name and sAMAccountName were identical. In my case, however, the display name was "AA BB" while the sAMAccountName was "aa", and I had only been attempting to log in using the sAMAccountName, which is why my user couldn't be found.
>
> I’ve now updated the configuration to use sAMAccountName as the `Username Attribute`, and everything is working as expected.

# Is web client integrated into RusetDesk server pro?
Yes, it is integrated, but it requires the $47.88/month plan or higher. 

> You can upgrade to any plan that satisfies: (number of users × 10) + number of devices ≥ 400, Examples include 10 users / 300 devices, 30 users / 100 devices, or 20 users / 200 devices. 

Once the Pro server is installed, you can access the web client via `https://<your-server-pro-dns>/web`.

For example, if your web console is `https://rustdesk.hello.com/static/index.html`, your web client will be `https://rustdesk.hello.com/web`.

To enable the self-hosted web client, you must configure your reverse proxy to support WebSocket Secure (WSS). Please follow [this](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms) to make the necessary changes.

BTW, WebSockets ≠ web client. They are two entirely different things. WebSockets is a technology that works in both native and web clients.

We mentioned a web client requiring a higher plan on the pricing page before, but then everyone emailed us asking about what a web client is. So we removed it from the pricing page.

Failure case:

> User: “Failed to connect to relay server, wss://[my-server-ip]:21119.”
>
> RustDesk: Please follow this https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms to config reverse proxy for wss. Then access your self-host web client with your domain name rather than ip. e.g. `https://mycompany.com/web`. This video also cover this, https://www.youtube.com/watch?v=MclmfYR3frk&t=731s
>
> User: I followed the steps in the instructions but still get the same error.
>
> RustDesk: If you configured relay server in web console (Setting -> Relay page) as `<ip>:21117`, or configured relay server on controlled side with `<ip>:21117`, or ran `hbbs` like this `hbbs -r <ip>:21117`, Please remove them.
>
> User: Thanks, it worked.

# WSS and CORS setup for web client

https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#8-add-websocket-secure-wss-support-for-the-id-server-and-relay-server-to-enable-secure-communication-for-all-platforms

and

https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/faq/#9-bypass-cors-if-using-rustdesk-public-web-client-httpsrustdeskcomweb

# How to customize self-hosted web client?

Since RustDesk Server Pro 1.7.2, we start to support customizing self-hosted web client.

Please put your icon file (`icon.svg` or `icon.png`) and customization file (`custom.txt`) in [the data (working) directory](https://github.com/rustdesk/rustdesk-server-pro/discussions/184#discussioncomment-14869941).

Here is an example of the `custom.txt`.

```
 app-name=HelloDesk
 hide-network-settings=Y
 disable-ab=Y
 disable-account=Y
 disable-group-panel=Y
 lang=de
 theme=light
 
 [override-settings]
 codec-preference=av1
```

By default, all options are default options, if you want to add override options, please put them under `override-settings` section as above.

For more options, please check https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/. Only controlling side options work.

# Does ip whitelist supports CIDR?

Yes, we added it, https://github.com/rustdesk/rustdesk/pull/2281

# What OSs does privacy mode support?

Windows only so far

# What OSs does remote printer support?

Windows as controlled side only so far

# What are the minimum OS requirements?

MacOS: 10.14
Windows 7+ or Windows Server 2012+
Linux: Ubuntu 18 equivalent, e.g. Debian 9, Fedora 28, openSUSE 15 etc
Android: Android 7.0

# Can we control iOS?

This is impossible so far since iOS does not allow this.

# Duplicate id of cloned system

- Change id from client (Pro only).
![image](https://github.com/user-attachments/assets/9ffada58-48d5-4ae3-96f0-e26006f4ada0)

- Change id from command line (Pro only).

Run from command line with admin priviledge (right click and choose `run as admin` from the menu)

`rustdesk.exe --set-id <id> | more` in cmd.exe 

or 

`rustdesk.exe --set-id <id> | Out-String` in powershell

Below id format is required.

<img width="740" height="405" alt="image" src="https://github.com/user-attachments/assets/314da1fa-104f-46df-ae68-f5d6788287c3" />

- Or you can try deleteing below directories (If the machines have different IP).

```
%AppData%\RustDesk\
C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\RustDesk
```

- Change machine id

For windows you should use [sysprep](https://www.google.com/search?q=sysprep+change+machine+id&oq=sysprep+change+machine+id&gs_lcrp=EgZjaHJvbWUyBggAEEUYOTIHCAEQABiABDIGCAIQABgeMgYIAxAAGB4yBggEEAAYHjIGCAUQABgeMgYIBhAAGB4yBggHEAAYHjIGCAgQABgeMgYICRAAGB7SAQg4MjQ1ajBqN6gCALACAA&sourceid=chrome&ie=UTF-8) to reset SID 

and reboot the system.

# Authenticate SMTP to Office 365

https://www.reddit.com/r/rustdesk/comments/1kh8f9j/authenticate_smtp_to_office_365/

# Skip the printer driver installation from command

https://rustdesk.com/docs/en/client/windows/msi/#installprinter

# How to know if the connection is encrypted.

There is an icon to indicate if it is encrypted, please hover mouse there, you will see info.

![image](https://github.com/user-attachments/assets/5c07faba-fa5f-4af0-9858-b62ab32fa22b)

# How to make RustDesk work properly in restricted network with 80/443 only.

There are two ways.
## http proxy

Set up http proxy: https://github.com/rustdesk/rustdesk/wiki/Set-up-http-proxy-server

## WebSocket

Build a custom client with [WebSocket allowed](https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#allow-websocket), you also need to set up server correctly with [WebSocket support](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/#6-set-up-websocket). If all your clients use WebSocket, you can close 21114-21119 UDP/TCP ports on firewall of self-host server, only open the 443 port.

# Pracise of backup server

- Follow https://github.com/rustdesk/rustdesk-server-pro/discussions/184 to backup files and sync database on backup server
- Migrate license to backup server (or share the same license under the same source ip)
- Change your dns (or reverse proxy, cloudflare etc, you can run the server totaly behind a reverse proxy via [Nginx stream](https://docs.nginx.com/nginx/admin-guide/load-balancer/tcp-udp-load-balancer/) or [WebSocket](https://github.com/rustdesk/rustdesk/wiki/FAQ#websocket)) to backup server

# Failed to start `--server` process in `--service` process.

When running in Windows Sandbox, it is not possible to obtain the user token from `winlogon.exe`, which prevents us from starting the --server process in the console user environment.

> [2025-06-04 09:32:02.777040 +01:00] ERROR [src\platform\windows.rs:695] Failed to launch privileged process: The parameter is incorrect. (os error 87)
>
> [2025-06-04 09:32:02.777506 +01:00] ERROR [src\platform\windows.rs:700] No process winlogon.exe

# Bandwidth limit

We do have default limit on the relay server

```
[2025-06-20 00:08:58.622600 +09:00] INFO [src/relay_server.rs:141] TOTAL_BANDWIDTH: 1024Mb/s
[2025-06-20 00:08:58.622612 +09:00] INFO [src/relay_server.rs:155] SINGLE_BANDWIDTH: 16Mb/s
```

we will release this limit on next version (Pro 1.6.2)

For now,

You can create a .env file under the working directory of `hbbs`/`hbbr` process. If you runs with docker, you should place it under `data` directory.

add below lines to .env

```
SINGLE_BANDWIDTH=256
LIMIT_SPEED=64
```

or higher values you want.
Then restart the container. You can see the change from the [logs of `hbbr`](https://github.com/rustdesk/rustdesk/wiki/FAQ#logs-of-hbbs-and-hbbr-rustdesk-server).

You can also set environment variables in Docker Compose as described here (for `hbbr` only): https://docs.docker.com/compose/how-tos/environment-variables/set-environment-variables/.

e.g.

```
services:
  hbbs:
    ...

  hbbr:
    ...
    environment:
      SINGLE_BANDWIDTH: 256
      LIMIT_SPEED: 64
```

then

```
docker compose down
docker compose up -d
```

`docker compose restart` won't apply the change of compose file.

# Connect to specific Windows RDP Session

https://x.com/rustdesk/status/1759445426267189273

# HIPPA compliance

https://www.reddit.com/r/rustdesk/comments/1lo9rlq/hippa_compliance/

# screen is white when start certain tools with Nvidea cards (ok if turning off nvidia cards)

You can try turn off `Capture Display with DirectX` on controlled side, which can be seen on `Settings` -> `General` -> `Other`. You can also disable this with custom client, https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#enable-directx-capture
# Windows service won't start on reboot

https://www.reddit.com/r/rustdesk/comments/1m0nuwu/windows_service_wont_start_on_reboot/

A small number of my Windows computers won't start rustdesk on boot. Starting manually always works. Uninstall, install, new versions has no effect. I fix it by setting the service to delayed start. Or leave this script on the desktop because the setting is reverted on every install.

```
@echo on
rem RustDesk does not autostart properly on some computers. Changing to delayed-auto fixes the problem
sc config rustdesk start= delayed-auto
pause
```

# Black application window on MacOS (Monterey) running on non-metal hardware through OCLP

https://github.com/rustdesk/rustdesk/discussions/12318

# I prefer to display device name only on devices page rather than username@devicename

Move mouse to the info icon on the header, you can choose to hide username.

<img width="320" height="166" alt="image" src="https://github.com/user-attachments/assets/f70462b6-673e-4e21-ab06-b8bdbfd5f86b" />

# error returned from database: (code: 5) database is locked #271

https://github.com/rustdesk/rustdesk-server-pro/discussions/271#discussioncomment-9855954

# Install without desktop shortcuts

`msiexec /i rustdesk.msi /quiet DESKTOPSHORTCUTS=0 STARTMENUSHORTCUT=0 PRINTER=0`

# RustDesk server Pro on Windows server is deprecated

The executable (`hbbs`/`hbbr`) is still maintained. We marked it as deprecated only because our support team lacks experience with Windows Server, which means we cannot provide effective assistance if you encounter any environment-related issues on Windows Server. If you are proficient with Windows Server, you can continue using it. Otherwise, we recommend switching to Linux for better support.

Here is an example, https://github.com/rustdesk/rustdesk/discussions/13312, they eventually migrated to Linux server.


# Unstable connection and "Failed to connect via rendezvous server: Please try later" on Windows server running RustDesk server

> User: For around 40% of the customers we have, when we connect via RustDesk, we keep getting Rendezvous errors.

> RustDesk: That's why we put below in our doc. Becaue we got similar reports.

![image](https://github.com/user-attachments/assets/1ec12faa-d135-40b9-bcbc-60d53b0d821d)

> User: I will change the system to a Linux Server this weekend and test it out

> User: Just wanted to thank you as the system is looking a lot more stable.

I would suggest migrating to a Linux server. We've encountered similar issues with several users who run RustDesk server on Windows servers, and in most cases, the problems were resolved after switching to Linux.

This is one of the reasons we are deprecating support for Windows servers in our [doc](https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/installscript/windows/).

# The RustDesk iOS app has no issue with Cert when connecting outside of local network. The issue is only when connecting on local network. 

> User: Found the issue, it was due to having only deployed the cert and not the full chain.

> RustDesk: Intersting, why does "not the full chain" cause "outside of local network" works, but local network not?

> User: My best guess is that the reason this worked is because we have an IIS reverse proxy in between the Internet and our Internal Linux server running Rust Desk. The reverse proxy was able verify the cert to create a secure connection between reverse proxy and the Linux server but when the iOS app was connecting directly to the Linux server on the local network if could not verify the cert. The odd part is the Desktop App, Self Hosted Web preview, and the iOS web browser all had no issue without the full chain and worked fine with just the cert. 

<img width="1319" height="713" alt="image" src="https://github.com/user-attachments/assets/8b5550a9-4e5c-4cff-a261-35ad40f93f8b" />

# How to restart (reboot) remote device?

Please right click on the tab, you will see it as below

![image](https://github.com/user-attachments/assets/54977b2c-8797-468c-a6d7-1383ba26f56f)

# Connection error, bytes remaining on stream

- case 1:

> RustDesk: I noticed in the previous logs that when the connection failed, the relay server was “REDACTED.WEBSITE.TO.RUSTDESK.SERVER2.com:21114.” Usually, the relay port is 21117. When I set my client's relay server to host:21114, 
> I replicated the "bytes remaining on stream" error. 
> Therefore, the cause of the error was the incorrect setting of the relay port to 21114.

> User: I don’t remember where I ever saw the relay being 21114, but that might have been something I set for testing and forgot to remove at any stage beyond that.
> Hopefully my mishap will help others with similar issues in the future, in case it happens again.

- case 2:

> I solved it by deleting folders under 
>
> C:\Windows\ServiceProfiles\LocalService\AppData\Roaming\ and %AppData%\

# I try to compile the client, but I get this error: “Failed to create: Payload Too Large”

Ensure you do not use too large file as the logo and icon.

# hostname change

we use Rustdesk with selfhosted Rustdesk Pro Server. If we change a hostname of a pc, the hostname doesnt refresh in the rustdesk client overview.

<img width="217" height="134" alt="image" src="https://github.com/user-attachments/assets/f269afd3-98b1-4056-b96f-4c6059eaea33" />



> This is expected. The hostname can only be changed once. After that, you need to modify it through the web console. If we allow further local changes, they would overwrite the hostname set in the web console.

# Authenticate administrator terminal with an Entra Joined Device Local Administrator 

https://github.com/rustdesk/rustdesk/discussions/12767#discussioncomment-14259970

# Audio not heard from Win11 because of Voicemeter

https://github.com/rustdesk/rustdesk/issues/2018#issuecomment-3239374964

# "color must be int, or tuple of one or two elements error" when build custom client

You can adjust the color mode bit depth in https://www.photopea.com/  and save them again.

#  Okta : error sending request for url (<OIDC auth URL>): error trying to connect: bad protocol version

> Any idea how we can get things working on 1.3 across the board (eventually)?

Sorry, no. `native-tls` might not support TLS 1.3, depending on the operating system.

On the rust side:

https://github.com/seanmonstar/reqwest/issues/2025#issuecomment-2010674997

https://github.com/seanmonstar/reqwest/issues/2025#issuecomment-2010698600

For windows, you may need to manually enable it.

https://learn.microsoft.com/en-us/answers/questions/1253847/how-to-enable-tls-1-3-on-windows-server-2022-havin

We use "native-tls" for better TLS support. We have to wait for a better solution at the lower level.

https://github.com/rustdesk/rustdesk-server-pro/issues/189

# Occasional artifacts on screen on Linux（tearing with NVIDIA)

https://github.com/rustdesk/rustdesk/issues/6857#issuecomment-2307048568

# Device list on web console

For normal non-admin user, the device list on web console only shows devices assigned to the user directly, rather than accessible devices (via device group / user group ). If you want to see all accessible devices, please check it on rustdesk client.

<img width="402" height="210" alt="image" src="https://github.com/user-attachments/assets/80f7a8eb-2160-4a52-983b-30a7deb43303" />

# Device group vs address book

The device groups are actually security groups used to restrict which users can access which group of devices (aka ACL).
https://rustdesk.com/docs/en/self-host/rustdesk-server-pro/permissions/

Address books are used to organize devices and manage passwords.

https://github.com/rustdesk/rustdesk-server-pro/discussions/809

# Upgrade RustDesk Server Pro on Windows.

If you install with RustDeskServer.setup.exe. Please backup db files and id_ed25519 files etc first. These files are located in two folders.

The db files are under `C:\WINDOWS\ServiceProfiles\LocalService\AppData\Roaming\RustDesk\config\`, the other files are under `C:\Program Files\RustDeskServer\bin`. You can backup the two directory directly.

Then please download the new RustDeskServer.setup.exe and run directly.

# hbbs keeps restarting, Error: Address in use

The reason is: the user also installed the rustdesk client on the server (and turn on direct acccess port 21118), there are port conflicts.

https://github.com/rustdesk/rustdesk-server-pro/issues/834

# Connect to the other self-hosting servers.

https://github.com/rustdesk/rustdesk/discussions/1258

# Possibilities to limit access to webconsole by IP/subnet

All web console files start with `/static/`, all api start with `/api/`. If you use NGINX, you can write some NGINX rule to limit what you want.

e.g.

```
     location /static/ {
         allow 192.168.1.0/24;    # Your office network
         allow 10.0.0.0/8;        # Private networks  
         allow YOUR.HOME.IP.HERE; # Your home IP
         deny all;

         proxy_pass http://127.0.0.1:21114;
         proxy_set_header Host $host;
         proxy_set_header X-Real-IP $remote_addr;
     }
```

# Multiple RustDesk IDs on the Same Device

https://github.com/rustdesk/rustdesk/discussions/14200

# OIDC Map groups (Pro)

OIDC Map Groups Behavior:

When a user first logs in:
  - Create any groups returned by OIDC that don't already exist.
  - Assign the user to only one group (specifically, the last one in the OIDC response).

Configurations:
  - Okta https://developer.okta.com/docs/guides/customize-tokens-groups-claim/main/#add-a-groups-claim-for-the-org-authorization-server
  - Azure (Entra ID) https://learn.microsoft.com/en-us/entra/identity-platform/optional-claims?tabs=manifest#configuring-group-optional-claims  
    Returning group names (instead of IDs) requires setting these fields:
```json
    "groupMembershipClaims": "ApplicationGroup",
    "optionalClaims": {
        "idToken": [
            {
                "name": "groups",
                "additionalProperties": [
                    "sam_account_name",
                    "cloud_displayname"
                ]
            }
        ]
    }
```

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/d0b0d66b-cae2-4e35-8cae-444a66347d6e" />


  - Keycloak Clients -> (your client) -> Client scopes -> (clientid)-dedicated -> Mappers -> Add mappers -> By configuration -> Group Membership  
              "Token Claim Name": "groups"
  - Gitlab.
    - The Private groups may also be returned in the "groups" claim.
    - Active and inactive groups are all returned.

# unexpected EOF during handshake

The TLS connection was blocked by the local firewall.

# why you don’t offer a free trial for self-host Pro? 

> User: Hi, can you say why you don’t offer a free trial?  We’ve worked with a few similar tools like GoTo’s resolve and AnyDesk, both gave us a month’s free trial.
>
> RustDesk: Thank you for your message.
>
>As mentioned in our previous email, our solution is a self-hosted platform. Because remote access software is often misused in real-world scenarios (for example, for fraudulent or malicious activities), we’re unable to provide a completely free trial. Instead, we offer short-term test licenses to allow proper evaluation before making any long-term commitment.
>
> I completely understand your question and appreciate your perspective. As an open-source project, we need to balance accessibility with responsible use, which is why we have this policy in place.
>
> That said, if this approach doesn’t align with your expectations, we fully understand and you are welcome to pass on our offering.

# Failed to upgrade rustdesk server Pro with  docker compose.

> User: Below does not work.

```
docker compose down
docker compose pull
docker compose up -d && docker compose logs -f  
```

>
> User: I did an apt-get update/upgrade and it is now updated.  There were a bunch of docker updates.  That may have fixed it.  I am on 1.8.1 now.


# Install RustDesk Printer During Setup

RustDesk Printer was installed by default in versions before 1.4.7.

Starting with version 1.4.8 and in nightly builds, it is no longer installed by default.

You can choose whether to install the RustDesk Printer driver during setup.

## UI

The printer option is unchecked by default (since 1.4.8). Users can check it manually when installing.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/6349f986-25b7-49a5-b1d4-cc7e56de122f" />

<img width="300" alt="image" src="https://github.com/user-attachments/assets/862193fb-19b8-4d15-905a-f35552b08dd1" />

## Command line

### MSI

https://rustdesk.com/docs/en/client/windows/msi/#installprinter

### EXE before 1.4.8

When installing with the `--silent-install` argument, the RustDesk Printer is also installed.

### EXE since 1.4.8 (nightly)

The option was added in https://github.com/rustdesk/rustdesk/pull/15191.

When installing with the `--silent-install` argument, you can optionally add `printer=1` or `printer=0`.

1. Neither `printer=1` nor `printer=0` (default option):
   - For a fresh installation, the printer driver will **not** be installed.
   - For an update installation, the printer driver installation status depends on the previous version's settings.

  ```shell
  rustdesk.exe --silent-install
  ```
2. `printer=1` - Force install the printer driver:
  ```shell
  rustdesk.exe --silent-install printer=1
  ```
3. `printer=0` - Force **not** to install the printer driver:
  ```shell
  rustdesk.exe --silent-install printer=0
  ```

## After Setup

If you need RustDesk Printer while using the app, you can install it here:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/779c57c6-d736-45bc-a0d5-5c20f670c8d0" />

We don't offer a separate uninstaller for the printer. To remove it:
  1. Win11. Go to Settings → Bluetooth & devices → Printers & scanners. Find RustDesk Printer, click it, then select Remove.
  2. Alternatively, uninstall the main RustDesk application.

## Show my cursor

This would be important so the remote party can point things out during a session. 

<img width="622" height="800" alt="b7586939-9513-40b8-8609-a6fb1d666725" src="https://github.com/user-attachments/assets/bb07d01c-7b0a-4e0a-a447-3be915315d13" />


## Too many open files (os error 24)

the hbbs process has reached its open-file descriptor limit.

For a Docker Compose installation, increase the nofile limit for both hbbs and hbbr:

```
services:
  hbbs:
    ulimits:
      nofile:
        soft: 1000000
        hard: 1000000

  hbbr:
    ulimits:
      nofile:
        soft: 1000000
        hard: 1000000
```

After modifying `compose.yml`, recreate the containers. A normal restart does not apply the new ulimits settings:

cd /path/to/compose.yml/directory

`docker compose down`
`docker compose up -d`

You can verify the new limit with:
```
HBBS_CONTAINER=hbbs

docker exec "$HBBS_CONTAINER" sh -c '
HBBS_PID=$(pidof hbbs)
grep -i "open files" /proc/$HBBS_PID/limits
'
```

Replace hbbs with the actual container name if necessary.

## High Availability / Primary-Standby Server

RustDesk Server Pro can use a **primary/standby setup** for failover.

**Preparation:**

1. Configure the **ID, Relay, and API Server** in clients using domain names instead of IP addresses.
2. Regularly back up the server data:
   https://github.com/rustdesk/rustdesk/wiki/FAQ#pracise-of-backup-server

**When switching to the standby server:**

1. Restore the latest backup to the standby server.
2. Migrate the license:
   https://github.com/rustdesk/rustdesk/wiki/FAQ#migrate-license-to-another-machine
3. Update the DNS records to point the server domains to the standby server IP.

After the DNS update, clients will connect to the standby server without reconfiguration.


## How to update RustDesk clients?

Whether you need to update RustDesk depends on your requirements. If the current version meets your needs, an immediate update is not required.

### Supported update methods

| Platform | Client | Update method |
| --- | --- | --- |
| Windows | Standard client (Flutter EXE/MSI) | Automatic update / **Update button** / [command line](https://github.com/rustdesk/rustdesk/wiki/FAQ#installupgrade-from-command-line-on-windows) / Manual |
| Windows | Custom client (Flutter EXE/MSI) | Automatic update / [command line](https://github.com/rustdesk/rustdesk/wiki/FAQ#installupgrade-from-command-line-on-windows) |
| Windows | Standard client (Sciter) | Automatic update / [command line](https://github.com/rustdesk/rustdesk/wiki/FAQ#installupgrade-from-command-line-on-windows) / Manual |
| Windows | Custom client (Sciter) | Automatic update / [command line](https://github.com/rustdesk/rustdesk/wiki/FAQ#installupgrade-from-command-line-on-windows) / Manual |
| macOS | Standard client | Automatic update / **Update button** / Manual / `--update` |
| macOS | Custom client | Manual / `--update` |
| Linux / Android | Standard / Custom client | Manual |

### Automatic update

Automatic update can be enabled in:

`Settings` → `General` → `Auto Update`

For custom clients, it can also be preset with:

```text
allow-auto-update=Y
```

See:

https://rustdesk.com/docs/en/self-host/client-configuration/advanced-settings/#allow-auto-update

For custom clients, automatic update updates the RustDesk core while keeping the custom client configuration.

### Update button

On supported Windows and macOS standard clients, click the **Update** button when a new version is available.

### `--update`

On macOS, `--update` can be used to update both standard and custom clients.

### Manual installation

Linux and Android need to be updated by downloading and installing the new version manually.

### Update with deployment tools

You can also use deployment tools such as **Microsoft Intune, GPO, MDM, or RMM** to distribute new versions.

If you need to change the custom client configuration, generate a new custom client and deploy the new package again.

If the **App Name** remains the same, the new version normally upgrades the existing installation instead of creating a second installation.

### Release notifications

RustDesk releases:

https://github.com/rustdesk/rustdesk/releases

Custom client release announcements:

https://github.com/rustdesk/rustdesk-server-pro/discussions