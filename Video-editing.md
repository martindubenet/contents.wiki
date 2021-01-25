## Converting a video to `.mp4` file format

![Video file](https://i.imgur.com/grF5xI5.png)

1. Install and launch [**VLC Media Player**](https://www.videolan.org/)
2. From the VLC menu, go to _**Media** ➥ **Convert/Save…**_
3. In the _File_ tab, click the _+Add…_ button and select your file to convert.
4. Click on the _**Convert/Save…**_ button at the bottom.
5. From the _Convert_ window, in the _Sectings_ section, choose the profile `Video - H.264 + MP3 (MP4)`.
6. In the _Destination_ folder, browse to confirm the folder destination.
7. Click _**Start**_ button.
8. Your done.

| [How to rip audio from YouTube video using VLC](https://www.online-tech-tips.com/google-softwaretips/how-to-rip-audio-from-youtube/) |
| --- |

## Reverting a video to make it play backward (on Windows OS)

![Play backward video](https://i.imgur.com/kx9LUMc.png)

1. http://ffmpeg.org/download.html
2. Choose the [_**Windows Builds**_](https://ffmpeg.zeranoe.com/builds/) option. This should take you to an other website.
3. Choose the _Architecture **Windows 64-bit**_
4. Unzip it on your workstation.
5. Rename your video file to `_Original.mp4`.
6. Copy/Paste your `_Original` file within the unzipped folder (step 4) `~\Downloads\ffmpeg-20XXXXXX-XXXXXXX-win64-static\bin`.
7. Right-click anywhere in the File Explorer window and select _Git Bash Here_ option from the contextual menu (assuming you have Git Bash installed).
8. Copy/Paste the following line within your Git Bash Terminal window:

```
./ffmpeg.exe -i _Original.mp4 -vf reverse -af areverse -c:v libx264 -preset fast -crf 22 _Reversed.mp4
```

9. The execution will go on printing about 100 lines after what you should see the new files `_Reversed.mp4` within File Explorer.

> Reference: [Reverse Video ◄ Easy Tutorial Windows/Mac OS X/Linux (_youtube_)](https://www.youtube.com/watch?v=AcQD9ZRO55w)