![FAQ](https://user-images.githubusercontent.com/37757984/82256992-20f7f600-990c-11ea-86b2-48c3c8746197.jpg)

[◄ Home](//github.com/commaai/openpilot/wiki)

Table of Contents
=================

   * [openpilot](#openpilot)
     * [How do I report a bug?](#how-do-i-report-a-bug)
     * [What is lateral control?](#what-is-lateral-control)
     * [What is longitudinal control?](#what-is-longitudinal-control)
     * [How does Lane Change Assist Work?](#how-does-lane-change-assist-work)
     * [How to change to a specific release?](#how-to-change-to-a-specific-release)
     * [Where is my dashcam video footage stored? How can I stitch the segments together?](#where-is-my-dashcam-video-footage-stored-how-can-i-stitch-the-segments-together)
     * [When are my videos uploaded to the cloud?](#when-are-my-videos-uploaded-to-the-cloud)
     * [I get "Unrecognized car / dash cam mode" after installing Openpilot](#i-get-unrecognized-car--dash-cam-mode-after-installing-openpilot)
   * [comma three](#comma-three)
     * [Why won't my comma three turn on?](#why-wont-my-comma-three-turn-on)
     * [What is a Dongle ID?](#what-is-a-dongle-id)
     * [Where can I find my Dongle ID?](#where-can-i-find-my-dongle-id)
     * [How do I delete my drives?](#how-do-i-delete-my-drives)
     * [How can I reset the device?](#how-can-i-reset-the-device)
     * [What is the comma three hardware?](#what-is-the-comma-three-hardware)
     * [Will the comma three kill my car battery?](#will-the-comma-three-kill-my-car-battery)
     * [My storage space is filling up, How long are drive segments kept on my device?](#my-storage-space-is-filling-up-how-long-are-drive-segments-kept-on-my-device)
   * [comma two](#comma-two)
   * [comma prime](#comma-prime)
     * [What are comma points for?](#what-are-comma-points-for)
   * [Development](#development)
     * [What is the openpilot development workflow? / What are the branches master, devel, and release?](#what-is-the-openpilot-development-workflow--what-are-the-branches-master-devel-and-release)
     * [What do the LED colors mean?](#what-do-the-led-colors-mean)
     * [How can I contribute?](#how-can-i-contribute)
   * [Discord Help](#discord-help)
     * [Before Asking a Question](#before-asking-a-question)
     * [How do I search on discord?](#how-do-i-search-on-discord)
     * [How do I read discord channel pins?](#how-do-i-read-discord-channel-pins)
     * [How do I read the channel description?](#how-do-i-read-the-channel-description)

# openpilot

### How do I report a bug?

**Note**: [The comma team will not debug data from fork code as "it just takes too much time to be sidetracked by hidden and unclear changes"](https://discord.com/channels/469524606043160576/616456819027607567/1042263657851142194). If your issue was produced on a fork, please try to reproduce it on either a master or release branch of comma's openpilot.

Use the search functionality of the [comma.ai community Discord](https://discord.comma.ai) and of [this GitHub Repository](https://github.com/commaai/openpilot/) to confirm the strange behavior you noticed was already reported or not. Either way, continue to collect a segment ID for a comment, reply, or a new report of when this bug occured.

To do that, find and scrub to the segment [(what's a segment?)](//api.comma.ai/#definitions) of interest of your drive in [comma connect](//connect.comma.ai), then click `More Info` and copy the segment ID to your clipboard by clicking on it. The segment ID is something like `50330d02g131d4393/000000cf--ef79431a8f/24`. Paste your clipboard into any place that requests a route or segment ID.

Video of getting the segment ID from [comma connect](https://connect.comma.ai):

<img height="400" alt="image" src="https://user-images.githubusercontent.com/5363/205464650-bec551fa-3320-4b3a-bdc6-63bea3cdb055.gif">

If your feedback is about the driver monitoring, go to [#driver-monitoring-feedback](//discord.comma.ai) and paste/share the segment ID with a description of the driver monitoring issue. This is more effective if you have driver video recording turned on in the settings. If not, turn it on now, and when it happens again, and report that incident.

If your feedback is about the driving behavior, go to [#start-here](//discord.comma.ai) and paste/share the segment ID with a description of the issue. 

![image](https://user-images.githubusercontent.com/5363/223794321-d38eb23e-4447-4ad0-b022-54c32a71f735.png)

You are also advised to tell your device to upload all related files, especially if you have a device with small storage due to space reclamation, but if you forget, comma staff can initiate that as well. You can initiate uploading by clicking on the `Files` button and selecting `upload ## files` under "All files". 

Screenshot of a #driving-feedback bug report on the [comma.ai community Discord](https://discord.comma.ai):

![image](https://user-images.githubusercontent.com/5363/223794623-4465e413-110e-414b-88de-a7debfed4c43.png)

Screenshot of `Files` menu to click to upload all files of a drive. Click on `upload ## files` under "All files":

<img height="400" alt="image" src="https://user-images.githubusercontent.com/5363/188815682-6694c2f8-1d77-468e-9152-75a709477c9a.png">

### What is lateral control?
In openpilot, lateral control means that openpilot can control your steering wheel.

### What is longitudinal control?
In openpilot, longitudinal control means that openpilot can control gas and brake. If a car uses stock longitudinal control, that means the stock system that came with you car is in control.

### How does Lane Change Assist Work?
Lane Change Assist only works at or above 30 mph/49 km/h. Activate the turn signal and, when it is safe to change lanes, gently nudge the wheel in the direction of the turn signal. **Always pay attention when changing lanes, openpilot has limited or no ability to check if changing lanes is safe.**

### How to change to a specific release?

See the instructions for how to [checkout a specific release](//github.com/commaai/openpilot/wiki/Update-Modify-openpilot#how-to-checkout-a-specific-release).

### When are my videos uploaded to the cloud?
With comma prime, low quality videos and condensed logs are uploaded constantly. When your device connects to Wi-Fi and the vehicle is stopped, it can upload the full logs and high quality videos if they are queued to upload from comma connect, or requested for training.

### Where is my dashcam video footage stored? How can I stitch the segments together?

Videos are stored on the device in `/data/media/0/realdata` as 1 minute segment directories.  Each directory contains the log data and video in `hevc` form.  You can stitch these videos together using this Linux command:

```
cat fcamera1.hevc fcamera2.hevc fcamera3.hevc > output.hevc
```

The Windows equivalent for binary file concatenation would be
```
copy /b fcamera1.hevc+fcamera2.hevc+fcamera3.hevc output.hevc
```

If you rename the videos in sequence, you can use the shorter command:

```
cat fcamera* > output.hevc
```

Yet another option that doesn't require any renaming, simply change the date and time to match the start of your drive:
```
cd /sdcard/realdata
find . -type f -wholename "*2020-08-01--09-01-14--*/*.hevc" -exec cat {} + > drive.hevc
```

The output.hevc file can be uploaded to YouTube straight away, or played in VLC. But many others won’t know what to do with a .hevc file. So if sending, then [download ffmpeg](//ffmpeg.org/download.html) and convert it first. To make a .mpg copy for emailing etc., put the output.hevc file in the same folder as the ffmpeg program, then run a command like
```
ffmpeg -I output.hevc -qscale:v 1 output.mpg
```
Step by step guide for accessing video files [here](../wiki/Video-Files).

### I get "Unrecognized car / dash cam mode" after installing Openpilot
If your car is on the compatibility list, follow these steps to fingerprint your car: https://github.com/commaai/openpilot/wiki/Fingerprinting

# comma three

### Why won't my comma three turn on?
The comma three is designed to be setup in the car. The USB-C to USB-C cable will only work when attached to the car harness in the vehicle. If you wish to power on the device inside, you must use a USB-A to USB-C cable and a wall charger.

### What is a Dongle ID?
The Dongle ID is what identifies your device. It can be used to look up drives, and troubleshoot.

### Where can I find my Dongle ID?
The device Dongle ID is found in `Settings -> Device -> Dongle ID`. If your device is paired with comma connect, you can also log into [connect.comma.ai](//connect.comma.ai) and grab your Dongle ID from the device list in the sidebar.

### How do I delete my drives?
Perform a factory reset to delete your drives fully (answer below this one). An uninstall / reinstall of openpilot will still keep the drives preserved on the device.

### How can I reset the device?
You can uninstall openpilot by heading into Settings -> Software, scrolling to the bottom and tapping "uninstall". The device will be ready to install new software.

You can install a custom fork using the comma installer URL (`https://installer.comma.ai/<user>/<branch>`). For example, to install the `master-ci` branch you should enter `https://installer.comma.ai/commaai/master-ci`. See [How to change to a specific release?](#how-to-change-to-a-specific-release)

You can also factory reset the device by tapping and holding on the comma logo while the device boots. After that, the factory reset screen will come up.

If the device is in a bad state and you cannot factory reset it normally, you should check out the [agnos](//github.com/commaai/agnos) repository for instructions to re-flash it using fastboot from a computer or laptop.

### What is the comma three hardware?
Read more on the [comma three](../wiki/comma-three) page.

### Will the comma three kill my car battery?
It shouldn't.  The comma three is designed to turn off after 30 hours of inactivity, or after a shorter amount of time if it senses the car battery is running low.

### My storage space is filling up, How long are drive segments kept on my device?
Videos are saved on your device until additional space is needed.  When less than 5GB or 10% of the drive space remains, the oldest segments will be deleted to clear up room.  On the comma three 32GB stores approximately 1 hour of footage. The more storage you have, the more driving video you can store. The 250GB stores approximately 15 hours of footage, while the crosscountry edition with 1TB storage can save stores approximately 60 hours of footage. The oldest segments will be deleted to make room for new segments even if the old segments have not been uploaded. Want your video footage saved for longer? – Sign up for [comma prime](//comma.ai/prime) for 1 year of video storage.

# comma two

The comma two is no longer supported. The most recent software release for the comma two is [`0.8.13.1`](//github.com/commaai/openpilot/blob/commatwo_master/RELEASES.md). Hot fixes may be pushed to the `commatwo_master` branch, but no new features will be released. Read more on the [comma two](../wiki/comma-two) page.

# comma prime

### What are comma points for?

What aren't they for? Same thing as Reddit karma.

# Development

### What is the openpilot development workflow? / What are the branches `master`, `devel`, and `release`?
Read [this Medium post on Externalization](//medium.com/@comma_ai/a-2020-theme-externalization-13b33326d8b3).

### What do the LED colors mean?
The LED indicates the status of the panda.

```
* White: CAN send enabled
* Red: This is your panda's heartbeat(power). It fades in and out
* Green: Bad firmware or firmware flashing (only green, fast)
* Blue (static): CAN detected
* Blue (fades in and out): power saving
```

### How can I contribute?

To contribute to the openpilot codebase:
* Know Python / C++ (depends on which part of OP you want to contribute to)
* Learn Git and Github Pull Requests
* Read comma's blog posts related to development: https://blog.comma.ai/ (older posts on https://comma-ai.medium.com/)
* Read the openpilot [`CONTRIBUTING.md`](//github.com/commaai/openpilot/blob/master/docs/CONTRIBUTING.md) file
* Look at the issues page on Github (Particularly the "good first issue" label: https://github.com/commaai/openpilot/labels/good%20first%20issue)
* Read through the code and understand the architecture
* Search Discord with any questions you think of before asking (as per #guidelines )

If you're not into coding, feel free to join the comma pencil movement! You can help comma train their driving model by annotating driving data.

Join the [Discord](//discord.comma.ai) and check out the pinned messages in the `#comma-pencil` channel!

# Discord Help

comma.ai is a very open company.  Their developers spend a lot of time on the Discord Server working with users and collaborating with other community developers.  This is awesome.  <u>But please don't abuse this.</u>  Asking questions that have already been answered is a waste of everyone's time.  Wasting developer time means slower improvements for us all.

### Before Asking a Question
Please follow the instructions on the #Guidelines channel, specifically:

```
• Is it answered on https://comma.ai/faq ?
• Is it answered on https://wiki.comma.ai/ ?
• Is the answer found in the pins of a related channel? (Discord Pins)
• Has the question been asked before? (Discord Search)
• Have you read the channel description to confirm this is the correct place for your question?
```

### How do I search on discord?
Basic word searching is simple, but you may have better luck if you use search modifiers:

![image](https://user-images.githubusercontent.com/3046315/88340440-afb03700-ccf0-11ea-8572-0fa203cf927d.png)

So if you have a question about a Toyota Camry you should search in the #toyota-lexus channel such as: `in:#toyota-lexus <search term>`

### How do I read discord channel pins?
On the web app, it is as simple as clicking on the pin icon in the top right of the channel:

![image](https://user-images.githubusercontent.com/3046315/88341372-55b07100-ccf2-11ea-8dbd-446492805946.png)

On the mobile app pins can be found by dragging from the right edge of the screen to the left.

### How do I read the channel description?
On the desktop/web app, the channel description is located at the top of the page.  If the description is truncated, you can click on it to read the entire contents:

![image](https://user-images.githubusercontent.com/3046315/88342237-e63b8100-ccf3-11ea-823a-660dfd1e3b99.png)

On the mobile app the channel description can be found by dragging from the right edge of the screen to the left.
