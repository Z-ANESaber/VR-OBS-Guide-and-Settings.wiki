# OBS Settings
So first up you click on the button labelled **"Settings"** in the bottom right corner. Simple stuff.

From here we can look at every page one by one:

## General
For the general tab I changed nothing and the settings here are all just preference and have no impact on video or stream performance. So feel free to have a look and see what you might want.
<br><br>
<img height=550 src="https://github.com/user-attachments/assets/659cd590-af75-45db-9ff8-e2c99a0c1876"></img>


## Appearance
That's just the look of the OBS interface. You can install [custom themes](https://obsproject.com/forum/resources/categories/themes.10/) made by the community.
<br><br>
<img height=550 src="https://github.com/user-attachments/assets/69d35409-bac7-419c-929f-0dcaece3fe16"></img>

## Stream
If you plan on streaming this is the place to go. On the top choose the website you want to stream on (e.g. Twitch, Youtube, ...)
Below you can choose how you want to connect OBS to your channel. Either using the recommended way of linking your account or using your stream key.
<br><br>
<img height=550 src="https://github.com/user-attachments/assets/c96684d7-3888-4e6e-b482-c5225a05dd8a"></img>

### Connect Account
> [!NOTE]  
> This option also let's you add chat windows in OBS, Alerts and much more.

1. Choose the option **"Connect Account"**
<br><br>
<img height=250 src="https://github.com/user-attachments/assets/23ffbf49-6f69-4316-8aff-5d2b5d22d17c"></img>
<br><br>
2. A window will open where you need to log into your account.
3. Once that is done **click apply** in OBS in the bottom right corner.
4. Done

### Using the stream key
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
<img height=550 src="https://github.com/user-attachments/assets/721a73d5-fbf9-4f71-b31f-0fe6c7d7faa2"></img>
<br><br>
**Twitch:**
<br><br>
<img height=250 src="https://github.com/user-attachments/assets/659b16e4-6864-478b-bd6f-2b51f113ea04"></img>
([Image credits](https://help.twitch.tv/s/article/twitch-stream-key-faq?language=en_US))
<br><br>
3. Paste the stream key into obs and **hit apply**

## Output
Now we're getting into the juicy stuff.
First up make sure **"Output Mode"** on the very top is set to **Advanced**
<br><br>
<img height=700 src="https://github.com/user-attachments/assets/85e92d9a-aa4d-41e3-a83d-0da5638ded30"></img>
<br><br>
For streaming these are the settings that I liked to use.

> [!NOTE]  
> For "Video Encoder" you might not have the option "NVIDIA NVENC AV1" and that's normal unless you have a RTX 40-Series GPU.
> Alternatives are shown further below.

### So what do all of these settings mean?
Audio Encoder - Can't be changed anyways so no need for trying


| Option | What it does    |
| ------------- |:-------------:| 
| Audio Encoder        | 30       | 0.142	     | 
| Video Encoder		    | 30	      |   0.933		
| Rescale Output	   | 90      |    0.656		 | 
| Rate Control		        | 60       |    0.587	   | 
| Bitrate    | 60		    |    0.649		 | 
| Bitrate    | 60		    |    0.649		 | 
| Bitrate    | 60		    |    0.649		 | 
| Bitrate    | 60		    |    0.649		 | 
| Bitrate    | 60		    |    0.649		 | 