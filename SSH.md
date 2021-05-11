![SSH into comma two](https://user-images.githubusercontent.com/37757984/82586797-0496cc00-9b4d-11ea-9e98-48d193cf38ff.jpg)

[◄ Home](https://github.com/commaai/openpilot/wiki)

**NOTE**: 🚧 openpilot 0.8.3 mandates usage of keys from a personal GitHub account and changes the SSH port from 8022 to 22. The content below is partially outdated for 0.8.3 and is in the process of being updated.

# Before You Start

1. You need a GitHub account. Make one.
2. Ensure SSH is on in the settings of your comma two. Found in `Settings -> Developer -> Enable SSH`
3. Enter a GitHub username in `Settings -> Developer -> GitHub Username`. You must use a private key of a public key saved in your GitHub settings.
4. Follow the steps [here](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/connecting-to-github-with-ssh): to create and test your GitHub SSH keys.

Table of Contents
=================

   * [Beginner](#beginner)
      * [Option 1 - Putty SSH Client](#option-1---putty-ssh-client)
      * [Option 2 - Preinstalled OpenSSH Client on Windows 10](#option-2---pre-installed-openssh-client-on-windows-10)
      * [Option 2.Mac - Preinstalled OpenSSH Client on macOS](#option-2mac---pre-installed-openssh-client-on-macos)
      * [Option 3 - Workbench](#option-3---workbench)
   * [Advanced](#advanced)
      * [OpenSSH or Similar Client](#openssh-or-similar-client)
      * [Connecting to ssh.comma.ai](#connecting-to-sshcommaai)
         * [Using OpenSSH](#using-openssh)
         * [Using Putty to Connect to ssh.comma.ai](#using-putty-to-connect-to-sshcommaai)
   * [Mobile SSH Clients](#mobile-ssh-clients)
   * [Troubleshoot SSH Issues](#troubleshoot-ssh-issues)
      * [I'm hotspotting my comma two/phone. What IP do I use?](#im-hotspotting-my-comma-twophone-what-ip-do-i-use)
      * [When SSH is automatically enabled/disabled](#when-ssh-is-automatically-enableddisabled)
      * [Invalid Format when trying to connect](#invalid-format-when-trying-to-connect)
      * [No route to host](#no-route-to-host)
      * [Permission denied (publickey,keyboard-interactive)](#permission-denied-publickeykeyboard-interactive)

# Beginner

## Option 1 - Putty SSH Client

(✨ Instructions are updated for 0.8.3+)

Putty is a simple beginner friendly way to connect to a comma device via SSH.
1. Download and install Putty.
2. Use PuTTYgen (part of Putty) to generate a key. Save both public (for reference) and private key. 
3. Copy the contents of the textbox (probably starts with ssh-rsa, this also in your public key file) and add it to https://github.com/settings/ssh/new
4. Get the IP address of your EON/C2 in settings under `Settings > WiFi > Open WiFi Settings > More Options > Three Dots in Top Left > Advanced` (Please make sure your EON and your computer connect to the same WiFi)
5. Go to `Settings [⚙️ icon] > Network > SSH Keys` and press **Add**. Enter your GitHub username and press "⏎". You should see the SSH Keys option change to include your GitHub username with the **Add** button changed to **Remove**.
   * If a GitHub username is already there, press **Remove**.
   * If you change or add new SSH keys on GitHub, you should repeat this step.
6. Make sure `Settings [⚙️ icon] > Network > Enable SSH` is enabled. It should be green.
7. Open Putty, and enter the hostname as `root@<ip_address>` where <ip_address> is your device IP and leave the port to `22` (screenshot below showing 8022 is from an older version):

![Putty Main Page](https://user-images.githubusercontent.com/3046315/87094708-3561bc00-c1f4-11ea-96c9-0029bda9664e.png)

8. Load the private key file in `Connection > SSH > Auth > Private key for authentication`:

![Putty Private Key](https://user-images.githubusercontent.com/3046315/86837824-54c1e300-c054-11ea-9b61-fdbfefa8e834.png)

9. Finally, click `Open` on the bottom of the program, and if all works correctly, an SSH connection will be created. You will see a prompt with "root@localhost:/data/openpilot$"

## Option 2 - Pre-installed OpenSSH client on Windows 10

(✨ Instructions are updated for 0.8.3+)

Windows 10 already comes with a SSH client and has everything you need to SSH into an EON/C2. No additional software download or installation required.

1. Open PowerShell. You can find PowerShell by pressing the Start Menu and typing "PowerShell".
   * You can copy and paste commands from this document by copying, and then "right-clicking" on the PowerShell window to "paste". Try _copying_ and running this command: `echo hello`. The PowerShell window should print out "hello".
2. Ensure you have a SSH key in the native Windows environment on this Windows machine that is added to GitHub:
   * "I already have a SSH key generated on this machine with OpenSSH from native Windows added to GitHub!"
      * That's great! Go to the `ssh -T git@github.com` check step and make sure that works. If that doesn't work, follow the "I've never setup" instructions.
   * "I've never setup and generated a SSH key on this machine with OpenSSH from native Windows and added it to GitHub."
      1. Run `ssh-keygen -t ed25519 -f $HOME/.ssh/id_ed25519`. When there is a prompt to "`Enter passphrase (empty for no passphrase):`", just press Enter.
         * This will generate a private key and public key and store them in a ".ssh" folder in your home directory folder on your machine.
      2. Run `Get-Content $HOME\.ssh\id_ed25519.pub | Set-Clipboard`
         * This will copy the contents of the file `id_ed25519.pub`, the public key counterpart to the private key generated in the previous step, to your clipboard.
      3. Visit https://github.com/settings/ssh/new, paste the contents of your clipboard to "*Key*", give it a name of your choice in "*Title*", and press **Add SSH Key**.
3. Run `ssh -T git@github.com` to check if GitHub is able to successfully identify you with the private key on your local system.
   * You should get "Hi \<your github username here\>! You've successfully authenticated, but GitHub does not provide shell access."
      * If you do not get this message, do/redo "I've never setup" instructions.
4. Make sure your EON/C2 and your computer connect to the same WiFi or network.
5. Get the IP address of your EON/C2 in settings under `Settings [⚙️ icon] > Network > WiFi Settings > Three Dots in Top Right > Advanced` and scroll to the bottom.
6. Go to `Settings [⚙️ icon] > Network > SSH Keys` and press **Add**. Enter your GitHub username and press "⏎". You should see the SSH Keys option change to include your GitHub username with the **Add** button changed to **Remove**.
   * If a GitHub username is already there, press **Remove**.
   * If you change or add new SSH keys on GitHub, you should repeat this step.
7. Make sure `Settings [⚙️ icon] > Network > Enable SSH` is enabled. It should be green.
8. Run the command `ssh root@555.555.555.555` after replacing `555.555.555.555` with the IP address you discovered in the settings earlier. You should see a blue-ish prompt with "/data/openpilot" which confirms you are connected.
   * [Older device/OS and "port 22: Connection Refused"?](#port-22-connection-refused)

## Option 2.Mac - Pre-installed OpenSSH client on macOS

(✨ Instructions are updated for 0.8.3+)

macOS already comes with a SSH client and has everything you need to SSH into an EON/C2. No additional software download or installation required.

1. Open Terminal. You can find Terminal by opening Spotlight in the top-right corner and typing "Terminal".
   * You can copy and paste commands from this document by copying, and then pasting with paste from the Edit menu. Try _copying_ and running this command: `echo hello`. The Terminal window should print out "hello".
2. Ensure you have a SSH key in this Mac that is added to GitHub:
   * "I already have a SSH key generated on this machine with OpenSSH from my Mac added to GitHub!"
      * That's great! Go to the `ssh -T git@github.com` check step and make sure that works. If that doesn't work, follow the "I've never setup" instructions.
   * "I've never setup and generated a SSH key on this machine with OpenSSH on this Mac and added it to GitHub."
      1. Run `ssh-keygen -t ed25519 -f $HOME/.ssh/id_ed25519`. When there is a prompt to "`Enter passphrase (empty for no passphrase):`", just press Return.
         * This will generate a private key and public key and store them in a ".ssh" folder in your home directory folder on your machine.
      2. Run `cat $HOME/.ssh/id_ed25519.pub | pbcopy`
         * This will copy the contents of the file `id_ed25519.pub`, the public key counterpart to the private key generated in the previous step, to your clipboard.
      3. Visit https://github.com/settings/ssh/new, paste the contents of your clipboard to "*Key*", give it a name of your choice in "*Title*", and press **Add SSH Key**.
3. Run `ssh -T git@github.com` to check if GitHub is able to successfully identify you with the private key on your local system.
   * You should get "Hi \<your github username here\>! You've successfully authenticated, but GitHub does not provide shell access."
      * If you do not get this message, do/redo "I've never setup" instructions.
4. Make sure your EON/C2 and your computer connect to the same WiFi or network.
5. Get the IP address of your EON/C2 in settings under `Settings [⚙️ icon] > Network > WiFi Settings > Three Dots in Top Right > Advanced` and scroll to the bottom.
6. Go to `Settings [⚙️ icon] > Network > SSH Keys` and press **Add**. Enter your GitHub username and press "⏎". You should see the SSH Keys option change to include your GitHub username with the **Add** button changed to **Remove**.
   * If a GitHub username is already there, press **Remove**.
   * If you change or add new SSH keys on GitHub, you should repeat this step.
7. Make sure `Settings [⚙️ icon] > Network > Enable SSH` is enabled. It should be green.
8. Run the command `ssh root@555.555.555.555` after replacing `555.555.555.555` with the IP address you discovered in the settings earlier. You should see a blue-ish prompt with "/data/openpilot" which confirms you are connected.
   * [Older device/OS and "port 22: Connection Refused"?](#port-22-connection-refused)

## Option 3 - Workbench

(✨ Instructions are updated for 0.8.3+)

[Workbench for Openpilot](https://github.com/jfrux/workbench#getting-started)
Workbench is a user-friendly desktop application for SSH ([Secure Shell](https://en.wikipedia.org/wiki/Secure_Shell)) into your android device running openpilot.
   * Note - Workbench is no longer maintained by the developer. Things may not always work as expected. It is suggested to learn how to SSH using a method above (which will help you if you want to SSH into other, non-comma, devices in the future.)
   * Note - With NEOS16 the default SSH key has been removed from the device. This means that Workbench (which uses the default SSH key) will no longer allow SSH connections to devices running NEOS16 (openpilot version 0.8.3). To allow support for 0.8.3 please follow the following instructions provided by @user2323#8474 in the discord. This requires having already opened workbench so it can generate the openpilot_rsa file.

1. Open Command Prompt (cmd.exe)
2. type: `ssh-keygen -t rsa -b 4096` and press enter when it asks where to save
3. You can either create a passphrase, or just leave it blank when it asks.
4. Create github account, if you dont have one.
5. Open github profile/settings, look for ssh/gpg keys on the left hand side
6. On your computer go to C:\Users\ [user]\ .ssh (Note that the .ssh folder will be hidden in Windows by default)
7. Copy everything from 'id_rsa.pub' (Make sure you open this file with notepad or some other text editor and not publisher) to the github 'new ssh key' section and add key after making a unique SSH title.
8. Open 'id_rsa' (NOT 'id_rsa.pub') and copy everything in it
9. Open 'openpilot_rsa' and paste the copied text from id_rsa here, overwriting what's in it and then save.
10. Go to your Eon Gold/C2 under dev settings look for enable ssh and add your github username (Might as well enable community features while you are here if you plan on using a custom fork)
   *(if you added it before doing these steps to be safe please remove it add it again so it rechecks github)
11. Now re-open workbench and you should be able to connect to your Eon Gold/C2!

# Advanced
This section assumes that you have used SSH before.  If you want to use Putty, use [the instructions above](https://github.com/commaai/openpilot/wiki/SSH#option-1---putty-ssh-client).

## OpenSSH or Similar Client
1. Download the private key [from the openpilot repo.](https://github.com/commaai/openpilot/blob/master/tools/ssh/id_rsa). Save the key file as a text file and name it something like key.pem.
2. Open a terminal
3. Run C$ chmod 600 key.pem` (otherwise, the system will think the text file is not safe).
4. Get the IP address of your comma two from `Settings > WiFi > Open WiFi Settings > More Options > Options (top right icon) > Advanced` (please make sure your comma two and your computer connect to the same WiFi).
5. Ping the device address from your computer to make sure it is reachable.
6. Under a Unix/Linux, macOS terminal or Windows 10 with OpenSSH, use the command:

```
$ssh root@<IP address of comma two> -p 8022 -i key.pem
```

Example:
```
$ ssh root@192.168.1.100 -p 8022 -i key.pem
```

## Connecting to ssh.comma.ai
### Using OpenSSH
The instructions on [ssh.comma.ai](https://ssh.comma.ai/) for a saved connection are slightly wrong.  If you want to connect to your comma device by typing `ssh comma-{dongleid}` your `~/.ssh/config` file should read as follows (Note the ${%h} entries in the ProxyCommand):

```
Host comma-*
  Port 22
  IdentityFile ~/.ssh/my_github_key
  ProxyCommand ssh ${%h}@ssh.comma.ai -W ${%h}:%p

Host ssh.comma.ai
  Hostname ssh.comma.ai
  Port 22
  IdentityFile ~/.ssh/my_github_key
```

Better yet, if you just want to connect directly to your vehicle without memorizing your DongleID you can do as follows (replacing <DongleID> with, you know the ID.  You can change the hostname <comma-rav4> to anything) then you can use `ssh comma-rav4`:

```
Host comma-rav4
  Port 22
  IdentityFile ~/.ssh/my_github_key
  ProxyCommand ssh <DongleID>@ssh.comma.ai -W <DongleID>:%p

Host ssh.comma.ai
  Port 22
  IdentityFile ~/.ssh/my_github_key
  Hostname ssh.comma.ai
```

The one time connection listed on [ssh.comma.ai](https://ssh.comma.ai/) works just fine.

### Using Putty to Connect to ssh.comma.ai
Using Putty to connect to ssh.comma.ai is a bit involved.  First, it assumes you have already gotten the direct SSH connection using Putty to work as described [above](#option-1---putty-ssh-client).

1. Start the pageant program (it is found in the same folder as Putty).
2. Pageant will load in your taskbar ![](https://user-images.githubusercontent.com/3046315/87094964-b456f480-c1f4-11ea-971e-57e4ba63e161.png).  Right click the icon and select View Keys

![](https://user-images.githubusercontent.com/3046315/87095063-e7998380-c1f4-11ea-9843-474119b4e6bb.png)

3. Click Add Key

![image](https://user-images.githubusercontent.com/3046315/87095188-24fe1100-c1f5-11ea-8c43-65abfbc20589.png)

4. Locate and select your private key `id_rsa.ppk`
5. After opening the key, you should see it in the key list

![image](https://user-images.githubusercontent.com/3046315/87095343-6ee6f700-c1f5-11ea-8749-6a91d55be424.png)

6. You can click Close (pageant will keep running)
7. Open Putty
8. In the Host Name enter `root@<dongleid>` where <dongleid> is your dongle id and Port `22`

![image](https://user-images.githubusercontent.com/3046315/87095535-c08f8180-c1f5-11ea-9e3d-69707f93d306.png)

9. Under `Connection > Proxy` enter the following:
- Proxy type `Local`
- Proxy hostname `ssh.comma.ai`
- Port `22`
- Telnet command or local proxy command `plink.exe -v %host@%proxyhost -nc %host:%port`

![image](https://user-images.githubusercontent.com/3046315/87095770-31cf3480-c1f6-11ea-9b42-3a37415d50c1.png)

10. Go back to `Session`
11. Type a name in `Saved Session`

![image](https://user-images.githubusercontent.com/3046315/87095535-c08f8180-c1f5-11ea-9e3d-69707f93d306.png)

12. Click `Save`
13. Click `Open`
14. You may get a few prompts to accept the server fingerprints.

You should now be connected to your device.  If you made any mistakes, you can load the saved session and fix the errors, but be sure to click `Save` after making any changes, or they will not be permanent.

Pageant will keep running until you log off your computer.  You can also exit pageant by right-clicking the taskbar icon and selecting `Exit`.

# Mobile SSH Clients

* Android
  * ConnectBot - https://f-droid.org/en/packages/org.connectbot/
  * Termius - https://play.google.com/store/apps/details?id=com.server.auditor.ssh.client
    - Supports Putty .ppk key.
  * JuiceSSH - https://play.google.com/store/apps/details?id=com.sonelli.juicessh

* iOS
  * Termius - https://apps.apple.com/us/app/termius-ssh-shell-console-terminal/id549039908

# Troubleshoot SSH Issues

## I'm hotspotting my comma two/phone. What IP do I use?
**If your Android phone is connected to comma two:** comma two should be 192.168.43.1

**If your comma two is connected to your Android phone:** comma two should be 192.168.43.2

**If you're connecting your comma two to an iPhone:** comma two should be 172.20.10.2


## When SSH is automatically enabled/disabled
**WiFi**\
SSH is automatically enabled with a clean comma 2 factory reset. It is disabled once you start installing dashcam or custom software. You then will need to enable SSH through the phone's UI settings if you want to SSH after install. SSH'ing into the phone before installing software (and typing `tmux a`) is helpful in understanding what is going on if you are having trouble performing your install.\
\
**LTE**\
You can always SSH via the LTE connection. Follow the guide here: [https://ssh.comma.ai](https://ssh.comma.ai)

## Invalid Format when trying to connect
Something is wrong with your private key.  Again, Putty and OpenSSH private keys are in different formats, make sure you are using the correct one.

## No route to host
The IP address to your device is wrong in some way.  Are both your computer and device on the same network, is the IP address typed correctly?

## Permission denied (publickey,keyboard-interactive)
This is a generic authentication error and could mean many things.  Did you enable SSH on the device?  If you entered a GitHub Username, did you use a private key that matches one in your GitHub account? Did you correctly download and save the private key file?  Does the private key have the correct permissions?

With the 0.8.3 update, the SSH requirements have changed. If you have previously SSH'd into your device, you may need to delete the old key from from the '/user/.ssh' folder. Remove the key from 'known_hosts' as well as the key file, especially if you have used workbench in the past.

## `port 22: Connection refused`

Older devices and OSes only listened on port 8022 in the past. Use port 8022 instead. 