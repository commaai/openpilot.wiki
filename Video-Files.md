There are a few methods for accessing video files.

Files remain on the comma device until they are uploaded or automatically deleted.
Use the following links to gain an understanding of what video segment(s) are needed:
* [comma connect](//connect.comma.ai)
* [comma useradmin](//useradmin.comma.ai)   (for preserving segments)
Use the Download Camera Segment and/or Copy Current Segment buttons to identify the segment timestamp info.
The timestamp is copied to your clipboard as text.

Direct Download, for if for some reason you want to access the Comma 3 dashcam footage without going through comma connect (dropped from view, banned, or etc.) .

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
The segment timestamp identified above will match a subfolder name. Download the target .hevc file, and surrounding .hevc files as desired. Name them in some sensical manner. They can be drag-and-dropped into a VLC window to play, but each file's timestamps/tracking may be incorrect until processed.


The output.hevc file can be uploaded to YouTube straight away for processing, or played in VLC.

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
Very few apps can play these files, and the ones which can, will default to a playback at 25 fps instead of 20 fps, speeding up the footage.

To combine multiple segments (if needed), use this linux command:

```
cat fcamera1.hevc fcamera2.hevc fcamera3.hevc > output.hevc
```

or this Windows command

```
copy /b fcamera1.hevc+fcamera2.hevc+fcamera3.hevc output.hevc
```

To fix the playback speed and put it in a usable container without re-encoding:

#### Making the HEVC more consumable in other applications that support HEVC mp4s.

1. [download ffmpeg](//ffmpeg.org/download.html)

2. Run ffmpeg against the video file

   ```
   ffmpeg -r 20 -i input.hevc -c copy -map 0 -vtag hvc1 output.mp4
   ```

#### Rendering with UI

It's a bit hardware intensive, but a tool like this can use comma/OP's internal route replay tools inside a Docker container to render and record short clips for posting. The primary platform for this is GitHub Codespaces which is free, but it can be run on a local computer that has more power if desired.

https://github.com/nelsonjchen/op-replay-clipper/

