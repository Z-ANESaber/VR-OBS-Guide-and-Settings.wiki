So first up you click on the button labelled **"Settings"** in the bottom right corner. Simple stuff.

From here we can look at every page one by one:

# General
For the **"General"** tab I changed nothing and the settings here are all just preference and have no impact on video or stream performance. So feel free to have a look and see what you might want.
<br><br>
<img height=550 src="https://github.com/user-attachments/assets/659cd590-af75-45db-9ff8-e2c99a0c1876"></img>


# Appearance
That's just the look of the OBS interface. You can install [custom themes](https://obsproject.com/forum/resources/categories/themes.10/) made by the community.
<br><br>
<img height=550 src="https://github.com/user-attachments/assets/69d35409-bac7-419c-929f-0dcaece3fe16"></img>

# Stream
If you plan on streaming this is the place to go. On the top choose the website you want to stream on (e.g. Twitch, Youtube, ...)
Below you can choose how you want to connect OBS to your channel. Either using the recommended way of linking your account or using your stream key.
<br><br>
<img height=550 src="https://github.com/user-attachments/assets/c96684d7-3888-4e6e-b482-c5225a05dd8a"></img>

## Connect Account
> [!NOTE]  
> This option also let's you add chat windows in OBS, Alerts and much more.

1. Choose the option **"Connect Account"**
<br><br>
<img height=250 src="https://github.com/user-attachments/assets/23ffbf49-6f69-4316-8aff-5d2b5d22d17c"></img>
<br><br>
2. A window will open where you need to log into your account.
3. Once that is done **click apply** in OBS in the bottom right corner.
4. Done

## Using the stream key
They call it advanced but it's really not that difficult.
1. Choose the option **"Use Stream Key"**
<br><br>
<img height=250 src="https://github.com/user-attachments/assets/f8964fd3-d493-42c7-a701-298c947fa561"></img>
<br><br>
2. Click **"Get Stream Key"** (make sure you are logged into your Twitch/YouTube account in your default browser)
<br><br>
<img height=250 src="https://github.com/user-attachments/assets/d5666eab-9bdd-4ecb-aa9f-4266993d6896"></img>
<br><br>
3. On the page that opens in your browser look for the words **"Stream Key"** and copy that
<br><br>
**YouTube:**
<br><br>
<img height=350 src="https://github.com/user-attachments/assets/721a73d5-fbf9-4f71-b31f-0fe6c7d7faa2"></img>
<br><br>
**Twitch:**
<br><br>
<img height=150 src="https://github.com/user-attachments/assets/659b16e4-6864-478b-bd6f-2b51f113ea04"></img>
([Image credits](https://help.twitch.tv/s/article/twitch-stream-key-faq?language=en_US))
<br><br>
3. Paste the stream key into obs and **hit apply**

# Output
Now we're getting into the juicy stuff.
## Streaming settings
First up make sure **"Output Mode"** on the very top is set to **Advanced**
<br><br>
<img height=700 src="https://github.com/user-attachments/assets/85e92d9a-aa4d-41e3-a83d-0da5638ded30"></img>
<br><br>
For streaming these are the settings that I liked to use.

> [!NOTE]  
> For "Video Encoder" you might not have the option "NVIDIA NVENC AV1" and that's normal unless you have a RTX 40-Series GPU.
> Alternatives are shown [here](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/2-%E2%80%90-OBS#oh-no-i-dont-have-av1nvenc).

## Recording settings
<br><br>
<img height=700 src="https://github.com/user-attachments/assets/aeb5cc5e-53bb-46eb-818a-820faa0810f4"></img>
<br><br>

> [!NOTE]  
> For "Video Encoder" you might not have the option "NVIDIA NVENC AV1" and that's normal unless you have a RTX 40-Series GPU.
> Alternatives are shown [here](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/2-%E2%80%90-OBS#oh-no-i-dont-have-av1nvenc).

## So what do all of these settings mean?
Buckle up, this is getting really technical
| Option | What it does    |
| ------------- |:-------------:| 
| Audio Encoder        | Can't be changed in Streaming mode anyways. Encoding is the way the signal is perceived. You have your input and it has to be converted in order to be used by obs. There are different ways of doing that and each encoder does it differently. Some sound better, some worse and some are more compatible than others. **FFMPEG AAC** is compatible with pretty much everything nowadays and sounds pretty good too so I would suggest using that.
| Video Encoder		    | Same thing as the audio encoder just for videos. Some encoders look better, some use less space than others and some are more compatible with platforms than others. If you need the highest level of compatibility I would suggest **H.264**. Do keep in mind this gives you worse looking videos overall. If all you care about is video quality then **H.265 (Also known as HEVC)** is a good option for everyone and **AV1** is the best in my opinion as long as your hardware supports it. **DO NOT CHOOSE AOM OR SVT AV1!** Also keep in mind if you choose an encoder that isn't supported by the platform or software you want to use it in you can use [Handbrake](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/3-(Optional)-%E2%80%90-Handbrake) to transcode the video to a different encoder. If you want to see the differences between encoders you can check out [this video.](https://www.youtube.com/watch?v=QI1ZBlRcAcg)  |   
| Recording Format (Recording mode only)       | Basically the container that is used to save your video. mp4 is the most compatible one overall. However mp4 has the disadvantage that if your OBS crashes during recordings then the entire file will be useless. That's why I'm using mkv because that format doesn't have this issue and looks the exact same just less compatible.
| Rescale Output	   | Rescales the video/stream into a different output resolution if you want that. Example: You record your stream in 4k but you want the actual stream to be in 1080p so you put your base resolution to 4k and set the rescale output to 1080p. For choosing the modes I would suggest [this video](https://www.youtube.com/watch?v=_0PxQSzl0OQ) to help you |   
| Bitrate    | How many kbits your video/stream will produce every second. The higher the number the bigger the file size/internet usage will be but the better it will look up to a certain point. Twitch recommends 6000kbits for 1080p and YouTube recommends 35.000kbits for 4k streams.|    
| Rate Control		        | The way the bitrate will be handled. There's **CBR (Constant BitRate)** means the bitrate will be locked and won't change. **VBR (Variable BitRate)** will fluctuate between the lowest and highest number you enter. **CQP (Constant Quality Priority)** will change the bitrate in the background but it will have a constant quality level. And **lossless** means there is no compression and it just has the quality straight from your game.|   
| Keyframe Interval| This adds a delay for OBS sending out keyframe information. Setting it to 2 for example means it takes at most 2 seconds for the viewers to see what is happening. |    
| Preset | Presets for how much the CPU will be stressed during recording/streaming. Fastest means least pressure on the CPU but worst quality and you can imagine what the rest means.|   
| Tuning | **High quality** looks better but might add latency to your inputs. If your PC isn't powerful enough you can go with **Low Latency** or **Ultra Low latency** mode. |   
| Multipass Mode| **Single pass** means each frame will be recorded once. **Two passes** means each frame will be rendered twice. Once in full quality and the other will be overlayed in either quarter resolution or full resolution. So you will basically have 2 frames overlayed for better looks. From my testing there was no significant difference between full resolution and quarter resolution two passes mode |    
| Max B-Frames| B-Frames exist to improve visual quality and reduce file size. A B-Frame encodes each frame by predicting how it should look by checking the previous and the next frame. Very technical but increasing this will just cause heavy performance drops so I would say keep it at 2  |   
| Look-ahead| This decides how many B-Frames your video needs by itself. If this setting is off then it will use the amount you put in the "Max B-Frames" option. |    
| Psycho Visual Tuning | Does some under-the-hood changes to your encoder to look better but with higher GPU-Usage |    
| GPU | Some people have multiple GPUs so this is where you set which to use for recordings. If you only have one GPU keep it at 0. |    

## Oh no, I don't have AV1/NVENC
Don't worry. Whether you use a older NVIDIA GPU or a AMD GPU, you can always get very similar looking videos to AV1 (just with the disadvantage of way bigger file sizes)

<br><br>
<img height=700 src="https://github.com/user-attachments/assets/7e1b2670-628e-42c3-afe1-71c953fe875f"></img>
<br><br>

<br><br>
<img height=700 src="https://github.com/user-attachments/assets/53f33a69-d2cf-42bd-bc09-1d684e7ae285"></img>
<br><br>

> [!NOTE]  
> Those screenshots were taken on Linux using the [Flatpak version of OBS](https://flathub.org/apps/com.obsproject.Studio) with a AMD GPU, so there might be some differences to the Windows version

# Audio
The audio tab is very straight forward.
<br><br>
<img height=400 src="https://github.com/user-attachments/assets/0bb838f5-44ea-491f-b61c-f6c06aabb005"></img>
<br><br>

The only really important option here is the **Sample rate**. Just use the highest available sample rate for you and that's it.
With the options below you can change microphone devices and output devices or fully disable them.

# Video
<br><br>
<img height=200 src="https://github.com/user-attachments/assets/78de29d7-e5d9-4dc0-a691-691054f6f49d"></img>
<br><br>

Here you can either use your monitor's resolution (which will be done automatically in most cases). <br>
Or you can choose a different one.
<br><br>
The **base resolution** is the input resolution that obs uses. So if your monitor is 4K then the input will be 4K as it is recording a 4K window.
You can also manually change it to 4K if you want, even when your monitor isn't that high resolution. Just beware that you will have bigger file sizes and more performance lost from going higher up.
<br><br>
I would suggest going with at least 1920x1080 because everything lower than that just looks noticeably worse on any recent monitors or TVs.
<br><br>
Here are the most used resolutions nowadays if you need them:

| Name | Resolution    |
| ------------- |:-------------:| 
| 4K / UHD        | 3840 x 2160 |
| 1440p        | 2560 x 1440 |
| 1080p       | 1920 x 1080 |

<br>

For the **FPS (Frames Per Second)** I picked 120 for my screen recordings. From my testing I have found that using 120 FPS and then later exporting and uploading the video at 60 FPS adds some more smoothness to the video rather than going with 60 FPS upfront. This effect isn't for everyone however so it would be good to test it yourself [(look at the sample footage for more details)](https://www.youtube.com/playlist?list=PLHbZJONuiKlZSSRF4Cr73jEdvhhe5ipLM)
<br><br>
> [!NOTE]  
> Using 120 FPS also doubles your file size compared to 60 FPS and puts heavier load onto your system.

<br>

| FPS | Usage |
| ------------- |:-------------:| 
| 120 or higher | Having the option of adding slowmotion later on |
| 60 | Gaming |
| 30 | Real camera footage |
| 24 | Cinematic video  |


# Hotkeys, Accessibility & Advanced
Those three tabs are all subjective and don't change anything about the video/stream quality.

> [!CAUTION]
> The "**Advanced"** tab is called Advanced for a reason so I would leave everything on default there unless you know what you're doing.

# Next (optional) page
So that's all you should know about recording in OBS. Now if you want you can check out the next pages where I go over some optional software you can use to further improve your video quality (no streaming this time, only recordings sorry) depending on your use case.

**[Next page](https://github.com/Z-ANESaber/VR-OBS-Guide-and-Settings/wiki/3-(Optional)-%E2%80%90-Handbrake)**