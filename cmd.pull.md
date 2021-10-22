`vodbot pull`; aliases `pull`, `download`

This is the downloading functionality of VodBot, which will pull VODs or Clips onto a local drive. Running `vodbot pull vods` or `vodbot pull clips` will download the VODs or Clips of the channels you have set to watch in your config file, as well as some useful metadata into JSON files. Metadata JSON files contain the date (in UTC time), the user that streamed, the title, and the video ID. Clips metadata have all that info in addition to clip author and view count. Chat logs will also be downloaded for VODs if enabled in your configuration file. Clips do not have specific chat files.

~~Running `vodbot pull list [channel]` will list the data available locally of all the VODs and Clips of all channels or any specified channel, sorted chronologically.~~

## Examples:
