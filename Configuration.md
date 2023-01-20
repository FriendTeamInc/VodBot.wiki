By default, VodBot loads a JSON formatted configuration file located in a folder dedicated to VodBot in the user's home directory. VodBot handles a lot of functions with default values taken from this config file. A config file and all the necessary directories are created after running `vodbot init`, which you can read about [here](https://github.com/NotQuiteApex/VodBot/wiki/cmd.init). An example is provided at the bottom of the page.

## Fields
These are all the fields that can be used and configured in the config file, and what they are. If you need an example of a full configuration file, there is one provided below.

### Channels
This is a list of JSON objects that each contain the following elements:
* `username`: a string, the twitch username of the channel to pull VODs, Clips, and chat logs from, specifically the string at the end of their page URL.
* `save_vods`: a boolean, determines whether VODs will be pulled for this channel.
* `save_clips`: a boolean, determines whether Clips will be pulled for this channel.
* `save_chat`: a boolean, determines whether chat logs will be pulled for this channel.

### Pull
* `save_vods`: a boolean, a master toggle for whether VODs will be pulled for any channel.
* `save_clips`: a boolean, a master toggle for whether Clips will be pulled for any channel.
* `save_chat`: a boolean, a master toggle for whether chat logs will be pulled for any channel.
* `gql_client`: a string, controls the client ID for the GQL API calls under the hood. Do not change unless you know what you're doing.

### Chat
When possible, VodBot will add chat logs from the stream to the video as subtitles in a separate file (or uploaded to YouTube with the video).
* `export_format`: a string, the format that the subtitles will be exported as when exporting videos. Can be "raw", "YTT", "RealText", or "SAMI".
* `message_display_time`: an integer, determines how long in seconds chat messages stay on screen as subtitles.
* `randomize_uncolored_names`: 
* `ytt_align`: 
* `ytt_anchor`: 
* `ytt_position_x`: 
* `ytt_position_y`: 

Info on the various formats VodBot supports:
* The "raw" format is the most basic export VodBot can do of chat logs, it is how VodBot saves chat logs internally. It is not intended to be human readable, you can read more [here](https://github.com/NotQuiteApex/VodBot/wiki/Tips#raw-chat-format).
* The "YTT" format is
* RealText is a markup language style of subtitles, and can be read about [here](http://sites.mpc.com.br/ric/realtext/RealText_tutor.html). It generally has the smallest filesize and preserves chat name colors.
* SAMI (or Synchronized Accessible Media Interchange) is another markup language for subtitles, you can read about it [here](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/dnacc/understanding-sami-1.0). It is a useful alternative if RealText is not supported for whatever reason.


### Stage
* `timezone`: a string, timezone of the VODs/Clips, used for description formatting. Must be a UTC string like '+0000' or '-0530'.
* `description_macros`: a dictionary of strings that can be formatted with special predefined strings, or other strings from the dictionary. The predefined strings are described below.
    * `date`: The date the stream started, formatted as year/month/day.
    * `streamer`: The streamer who the video is of.
    * `streamers`: A list of all the streamers in the video, created when staged.
    * `link`: The link to the twitch of the `streamer`.
    * `links`: A space delimited string of all the links of the streamers, created when staged.
* `delete_on_export`: a boolean switch for if staged data should be deleted on a successful export. By default, this value is true.
* `delete_on_upload`: a boolean switch for if staged data should be deleted on a successful upload. By default, this value is true.

### Export
* `ffmpeg_loglevel`: a string of logging output level of ffmpeg. Default is "warning" for potential issues of outputted file, but can also be "error" for major problems and "fatal" and problems that cause crashes.
* `video_enable`: a boolean, a toggle for if videos should be exported from staged data.
* `chat_enable`: a boolean, a toggle for if chat logs should be exported from staged data.
* `thumbnail_enable`: a boolean, a toggle for if thumbnails should be exported from staged data.

### Upload
Below are files specific to the `vodbot upload` use case. These are specific to a Google Cloud App, you must register your own with Google with the "YouTube Data v3" API, *these should be stored in a secure place and never shared.*  It should be noted immediately that VodBot cannot upload videos publicly without approval from YouTube, I am working on a solution but VodBot cannot upload to YouTube without limitations currently. Sorry for the inconvience!
* `chat_enable`: a boolean, a toggle for if chat logs should be uploaded from staged data.
* `thumbnail_enable`: a boolean, a toggle for if thumbnails should be uploaded from staged data.
* `client_path`: a string, the full path to the Google Client OAuth 2.0 JSON, a file with credentials that allow VodBot to use Google's API.
* `session_path`: Full path to where VodBot should store it's session JSON data, a file with credentials that allows VodBot to act on your behalf to upload YouTube content.
* `chunk_size`: an integer, the size of data that VodBot uploads at a time to YouTube. Must be a minimum of 262144, but is recommended to be some larger multiple of this value.

### Thumbnail
* `enable`: 
* `canvas_width`: 
* `canvas_height`: 
* `screenshot_position`: 
* `cover_position`: 
* `cover_filepath`: 
* `text_position`: 
* `text_font`: 
* `text_size`: 
* `head_positions`: 
* `head_order`: 
* `heads`: 
* `game_position`: 
* `games`: 

#### ThumbnailPosition
* `x`: 
* `y`: 
* `ox`: 
* `oy`: 
* `s`: 

#### ThumbnailIcon
* `ox`: 
* `oy`: 
* `s`: 
* `filepath`: 

### Webhooks
* `pull_vod`: 
* `pull_clip`: 
* `pull_error`: 
* `pull_job_done`: 
* `export_video`: 
* `export_error`: 
* `export_job_done`: 
* `upload_video`: 
* `upload_error`: 
* `upload_job_done`: 
* `vodbot_error`: 
* `enable`: 
* `message`: 
* `avatar_url`: 
* `username`: 
* `url`: 

#### WebhookBase
* `enable`: 
* `message`: 
* `avatar_url`: 
* `username`: 
* `url`: 

### Directories
Places where VodBot will write or read important info to or from. It's recommended the VOD and Clip directories be on a multidisk array for safe keeping, as these files are massive. The stage and temp directory are recommended to be placed in a scratch directory, since files are written and erased from there a lot. The thumbnail directory is for holding useful assets for generating thumbnails VodBot will make the directories if they are not present.
* `vods`: Full path to where VOD files are stored. This should be a safe place!
* `clips`: Full path to where Clip files are stored. This should be a safe place!
* `temp`: Full path to where VodBot will store sections of video during either the download or upload process, as well as other temporary files like chat logs and thumbnails. It is recommended this path is on a scratch storage device.
* `stage`: Full path to where VodBot will store text files of StageData, for use in exporting/uploading videos.
* `thumbnail`: Full path to where thumbnail files are stored. This path is prepended to any filepath related to thumbnail files.

# Example Config File
```json
{
	"channels": [
		{
			"username": "notquiteapex",
			"save_vods": false,
			"save_clips": true,
			"save_chat": true
		}
	],
	
	"pull": {
    "save_vods": true,
    "save_clips": true,
		"save_chat": true,

		"gql_client": "kimne78kx3ncx6brgo4mv6wki5h1ko"
	},
	
	"chat": {
		"export_format": "YTT",
		"message_display_time": 10,
		"randomize_uncolored_names": true,
		
		"ytt_align": "left", "ytt_anchor": 6,
		"ytt_position_x": 0, "ytt_position_y": 100
	},
	
	"stage": {
		"timezone": "-0400",
		
		"description_macros": {
			"captions": "Want to see stream chat? ► Enable closed captions w/ 'English - Chat'.",
			"watch": "Watch streams live ► {links}",
			"content": "Watch our content ► https://youtube.friendteam.biz",
			"archive": "Watch past streams ► https://archive.friendteam.biz",
			"discord": "Join the FTI Discord ► https://discord.friendteam.biz",
			"vodbot": "Archived by VodBot ► https://vodbot.friendteam.biz",
			"e": "on {date}.\n\n{captions}\n\n{watch}\n{content}\n{archive}\n{discord}\n\n{vodbot}"
		},
		
		"delete_on_export": true,
		"delete_on_upload": true
	},
	
	"export": {
		"ffmpeg_loglevel": "warning",
		
		"chat_enable": true,
		"video_enable": true,
		"thumbnail_enable": true
	},
	
	"upload": {
		"client_path": "C:\\Users\\Apex\\.vodbot\\yt-client.json",
		"session_path": "C:\\Users\\Apex\\.vodbot\\yt-session.json",

    "chunk_size": 262144,
		
		"chat_enable": true,
		"thumbnail_enable": true
	},
	
	"thumbnail": {
		"enable": true,
		
		"canvas_width": 1280, "canvas_height": 720,
		"screenshot_position": { "x":300,"y":0 },
		"cover_position": { "x":0,"y":0 },
		"cover_filepath": "cover.png",
		
		"text_position": { "x":450,"y":10 },
		"text_size": "160",
		"text_font": "Ubuntu-BI.ttf",
		
		"head_order": [ 14,15,16,17,13,12,11,10, 0,1,2,3,4,5,6,7,8,9 ],
		"head_positions": [
			{"x":290, "y":435, "s":2}
		],
		"heads": {
			"apex":   { "ox": 92,  "oy": 130, "s": 1, "filepath": "heads\\apex.png" },
		},
		
		"game_position": { "x":230, "y":120 },
		"games": {
			"minecraft": { "ox": 213, "oy": 120, "s": 1, "filepath": "games\\mchc.png" },
			"dorffort":  { "ox": 237, "oy": 95,  "filepath": "games\\dorffort.png" },
			"tboi-rep":  { "ox": 231, "oy": 130, "filepath": "games\\tboirep.png" },
			"noita":     { "ox": 172, "oy": 115, "filepath": "games\\noita.png" },
			"celeste":   { "ox": 155, "oy": 125, "filepath": "games\\celeste.png" },
			"openfort":  { "ox": 177, "oy": 125, "filepath": "games\\openfortress.png" }
		}
	},
	
	"directories": {
		"vods":      "/mnt/archive/vods",
		"clips":     "/mnt/archive/clips",
		"temp":      "/mnt/scratch/vodbot/temp",
		"stage":     "/home/apex/.vodbot/stage",
		"thumbnail": "/home/apex/.vodbot/thumbnail"
	}
}
```

I use VodBot on Linux, so these paths are POSIX based, but Windows paths must have all backslashes replaced with double backslashes. (i.e. the path `C:\Users\Apex\Desktop\` should be written as `"C:\\Users\\Apex\\Desktop\\"` in the JSON)
