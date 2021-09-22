By default, VodBot loads a JSON formatted configuration file located in a folder dedicated to VodBot in the user's home directory. VodBot handles a lot of functions with default values taken from this config file. A config file and all the necessary directories are created after running `vodbot init`, which you can read about [here](https://github.com/NotQuiteApex/VodBot/wiki/cmd.init).

## Fields
These are all the fields that can be used in the config file, and what they are. If you need an example of a full configuration file, there is one provided below.

* `twitch_channels`: a list of names of channels on twitch to pull VODs and clips from, specifically the names at the end of their page URLs.
* `stage_timezone`: Timezone of the VODs/Clips, used for description formatting. Must be a UTC string like '+0000' or '-0530'.
* `stage_format`: A dictionary of strings that can be formatted with special predefined strings, or other strings from the dictionary. The predefined strings are described below.
    * `date`: The date the stream started, formatted as year/month/day.
    * `streamer`: The streamer who the video is of.
    * `streamers`: A list of all the streamers in the video, created when staged.
    * `link`: The link to the twitch of the `streamer`.
    * `links`: A space delimited string of all the links of the streamers, created when staged.
* `stage_upload_delete`: A boolean switch for if staged data should be deleted on a successful upload. By default, this value is true, and will cause stages to be deleted when operation completes successfully.
* `stage_export_delete`: A boolean switch for if staged data should be deleted on a successful export. By default, this value is true.
* `ffmpeg_loglevel`: Logging output level of ffmpeg. Default is "warning" for potential issues of outputted file, but can also be "error" for major problems and "fatal" and problems that cause crashes.
* `vod_dir`: Full path to where VOD files are stored. This should be a safe place!
* `clip_dir`: Full path to where Clip files are stored. This should be a safe place!
* `temp_dir`: Full path to where VodBot will store sections of video to either download or upload. It is recommended this path is on a fast-to-write-to storage device.
* `stage_dir`: Full path to where VodBot will store text files of StageData, for use in uploading videos.

* Below are files specific to the `vodbot upload` use case. These are specific to a Google Cloud App, you must register your own with Google with the "YouTube Data v3" API, *these should be stored in a secure place.*
    * `youtube_client_path`: Full path to the Client OAuth 2.0 JSON.
    * `youtube_pickle_path`: Full path to where VodBot should store it's session data.

### Example config file
This is the one I use to manage my own VODs/Clips! I use VodBot on Linux, so these paths are POSIX based, but Windows paths can be entered like normal.

```json
{
  "twitch_channels": [ "vivicaster",
    "alkana", "hylianswordsman1"
    "juicibit", "notquiteapex",
    "pissyellowcrocs", "percy_creates"
  ],

  "stage_timezone": "-0400",
  "stage_format": {
    "watch": "-- Watch live at {links}",
    "discord": "-- Join the Discord https://discord.gg/v2t6uag",
    "credits": "\n{watch}\n{discord}"
  },

  "youtube_client_path": "/root/.vodbot/yt-client.json",
  "youtube_pickle_path": "/root/.vodbot/yt-api-keys.pkl",

  "vod_dir": "/mnt/md0/vods",
  "clip_dir": "/mnt/md0/clips",
  "temp_dir": "/root/.vodbot/temp",
  "stage_dir": "/root/.vodbot/stage",
}
```
