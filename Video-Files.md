There are a few methods for accessing video files.

Files remain on the comma three device until they are automatically deleted due to space pressure.

* 1TB stores approximately 60 hours of data/footage

* 250GB stores approximately 15 hours of data/footage

* 128GB (C3X) stores approximately 7 hours of data/footage

* 32GB stores approximately 1 hour of data/footage

Here's a WolframAlpha link for a storage size calculator (Adjust the first factor to 2 if driver video recording is disabled): 

https://www.wolframalpha.com/input?i=%28%28%28%283*76MB%29%2B12MB%2B3MB%2B1MB%29%29%2Fminute%29*1+hour

Per minute:

* 76 MB each for forward/tele camera, extended/wide camera, and driver camera (if enabled). All HEVC/H.265.
* 12 MB each for low bitrate H.264 encoding forward camera for preview purposes.
* 3 MB for Full Raw Logs
* 1 MB for Trimmed Lite Logs

Use the following links to gain an understanding of what video segment(s) are needed:

* [comma connect](//connect.comma.ai)
* [comma useradmin](//useradmin.comma.ai)   

Use the Files dropdown to queue raw camera video file HEVC segments for upload and to download them and/or copy current segment ID buttons download raw video files or to identify the segment IDs.

The Segment ID is copied to your clipboard as text.

Alternatively, direct download, for if for some reason you want to access the Comma Device dashcam footage without going through comma connect (dropped from view, banned, or etc.) .

* [SFTP](#SFTP)
* [SSH](#SSH)

[Playback and processing](#Playback)

### SFTP

Requires a Github account, making encryption keys, enabled SSH on the device, and installing a SFTP client on your computer

Software SFTP Clients:

* [Filezilla](//filezilla-project.org/)
* [WinSCP](//sourceforge.net/projects/winscp/)


##### comma three

Host Name: IP Address, Port: 22, Username: comma

Once connected, start in path:

```
/data/media/0/realdata
```

##### comma two

Host Name: IP Address, Port: 8022, Username: root

Once connected, start in path:
```
/sdcard/realdata/
```

The segment timestamp identified above will match a subfolder name. Download the target .hevc file, and surrounding .hevc files as desired. Name them in some sensical manner. They can be drag-and-dropped into a VLC window to play, but each file's timestamps/FPS/tracking may be incorrect until processed.

The output.hevc file can be uploaded to YouTube straight away for processing (**with an incorrect FPS**), or played in [VLC](https://www.videolan.org/vlc/). However, without correcting the FPS as mentioned later in this page, the video will look sped up.

### SSH

Requires a Github account, making encryption keys and enabled SSH on the device.

To connect to your comma device with SSH please see [SSH](//github.com/commaai/openpilot/wiki/SSH).

To download the video files locally to your machine you can use SCP (secure copy protocol.) If your use case is to download all files you could run the following from a terminal on your local machine.
#### comma three
```
scp -r -i ~/.ssh/<your_private_key> comma@<your_commas_ip_address>:/data/media/0/realdata ~/<desired_destination>
```
#### comma two
```
scp -r -i ~/.ssh/<your_private_key> root@<your_commas_ip_address>:/sdcard/realdata/ ~/<desired_destination>
```

### Playback

Very few apps such as VLC can play these files, and the ones which can, will default to a playback at 25 fps instead of 20 fps, speeding up the footage.

To combine multiple segments (if needed), use this linux command:

```
cat fcamera1.hevc fcamera2.hevc fcamera3.hevc > output.hevc
```

or this Windows command

```
copy /b fcamera1.hevc+fcamera2.hevc+fcamera3.hevc output.hevc
```

To fix the playback speed and put it in a usable container without re-encoding/transcoding:

#### Making the `.hevc` file more consumable in other applications that support H.265/HEVC .MP4 files.

These steps will produce a .MP4 file that can be played in many video players or uploaded to a web service at the correct 20 FPS if they support .H265/HEVC. 

##### Local

1. [download ffmpeg](//ffmpeg.org/download.html)

2. Run ffmpeg against the video file

   ```
   ffmpeg -r 20 -i input.hevc -c copy -map 0 -vtag hvc1 output.mp4
   ```

##### Browser (ffmpeg-online)

It may be complicated to install ffmpeg or you just don't want to. You can use an online tool to perform the conversion then.

1. Visit https://ffmpeg-online.vercel.app/?inputOptions=-r%2020%20-i&outputOptions=-c%20copy%20-map%200%20-vtag%20hvc1

2. "Upload" the `.hevc` file. 
   * Technically it never gets uploaded to a server, but the file is loaded into the web page running on your computer to be processed .

3. Ensure the settings are what it is below, with changes to the output file name as you desire.

   Field 1: `-r 20 -i`

   Field 3: `-c copy -map 0 -vtag hvc1`

   It should look somewhat similar to this:
   
   <img width="604" alt="image" src="https://user-images.githubusercontent.com/5363/209357264-457f969d-7e6e-402b-b538-b060d4b67271.png">

4. Click the `run` button, let it process, and then click the `download file` link that appears below.

###### Discord H.264 and < 50 MB

Discord only inlines <50 MB H.264 MP4 files for playback. If you just have an .HEVC file and want to post it on Discord, you should use this alternative preset link to correct the FPS, transcode, and recompress. It will take about 10 minutes or more depending on your processor speed.

https://ffmpeg-online.vercel.app/?inputOptions=-r%2020%20-i&output=output.mp4&outputOptions=-b%3Av%206M


#### Cutting

https://github.com/mifi/lossless-cut is a cool way to join/trim/cut videos without any loss in quality.

#### Rendering with UI (Comma 3 + Comma Connect Required)

It's a bit hardware intensive, but a tool like this can use comma/OP's internal route replay tools inside a Docker container to render and record short clips for posting. The primary platform for this is GitHub Codespaces which is free, but it can be run on a local computer that has more power if desired.

https://github.com/nelsonjchen/op-replay-clipper/

https://user-images.githubusercontent.com/5363/219708673-4673f4ff-9b47-4c57-9be3-65f3ea703f3f.mp4
