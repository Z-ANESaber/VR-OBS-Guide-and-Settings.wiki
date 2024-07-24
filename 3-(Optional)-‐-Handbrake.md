# Why would you want to use this?
Let's say you are recording with either the **H.265(HEVC)** or **AV1** video codec. Or maybe you are using the **mkv** file container instead of mp4. In both of those cases you are probably going to run into compatibility issues with your editing software or the platform you want to post on. <br><br>
In those cases Handbrake can be really handy as you can just throw your video into the software and start changing the codecs, containers, compressions and much more. This process is called **Transcoding**.

> [!NOTE]  
> Transcoding can lead to worse video and audio quality depending on what you change it to.

# Settings
## Summary Tab

<img height=550 src="https://github.com/user-attachments/assets/59100337-a16b-4a15-a690-8f9b96ab2754"></img>
<br><br>
Here it is summarizing everything you set in the other tabs.<br>

| Option | What it does    |
| ------------- |:-------------:| 
| Format        | Changes file format. MP4 is the most compatible so for transcoding I go with that. [For more information read the section called "Recording Format" here](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/2-%E2%80%90-OBS#so-what-do-all-of-these-settings-mean)  |
| Allign A/V Start | A fix for some older players that might not sync up audio and video correctly. Just leave this on just in-case  |
| iPod 5G Support | Makes your video viewable on an iPod 5G. Do people even watch videos on that?  |
| Passthru Common Metadata | Metadata allows anyone to look at your videos details. In the case of screen recordings it can be your settings used. For real camera recordings this also includes GPS location so be aware of that.  |

## Dimensions Tab
<img height=350 src="https://github.com/user-attachments/assets/797463a2-594f-41c2-b7e8-06c6c38221a9"></img>
<br><br>
Here you can change the positon, rotation and resolution of your video. I would only change the **"Resolution Limit"** if you have to and **"Allow Upscaling"**. I would always suggest doing rotation and position adjustments in a video editing program. 

## Filters Tab
<img height=350 src="https://github.com/user-attachments/assets/cf57e485-4331-4008-9a5d-ed5ec205d8df"></img>
<br><br>
Same thing here. Just do that kind of stuff in an editing program.

## Video Tab
<img height=350 src="https://github.com/user-attachments/assets/68cb07d7-17e8-43a9-9156-ff05e32cfbcb"></img>
<br><br>

| Option | What it does    |
| ------------- |:-------------:| 
| Video Encoder | [Read the section called "Video Encoder" here to learn more about it](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/2-%E2%80%90-OBS#so-what-do-all-of-these-settings-mean)  |
| Framerate | Frames that go by every second. Make sure it is a constant framerate. The higher this number is the smoother your video looks. [For more information check the FPS table here.](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/2-%E2%80%90-OBS#video) |
| Encoder Preset | The slower the encoder works the better it looks. But also more performance lost.  |
| Encoder Profile | Same thing. Higher is better but takes more performance. |
| Constant Quality | The lower the number the better it looks. But also higher file sizes. [Check the "Rate Control" section here to learn more.](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/2-%E2%80%90-OBS#so-what-do-all-of-these-settings-mean) |

## Audio Tab
<img height=150 src="https://github.com/user-attachments/assets/683b033a-7239-4971-860a-406b44f86de2"></img>
<br><br>
Here I leave everything default except the Bitrate, which I max out fully for the best audio quality. You can add **"Gain"** if you want to, which makes the audio louder if it is otherwise too quiet. But again I would just do that in an editing software.



**[Next page](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/4-(Optional)-%E2%80%90-Voukoder)**