# Installation
If you don't already, you'll need at least Python 3.6 or newer. You can download it [here](https://www.python.org/). Python 2 is not supported, and never will be.

To install VodBot, clone the repo or download a zip of the repo, and run the command `pip install .` inside the repo directory in your terminal or command line of choice. From there on, VodBot can be run with the command `vodbot`.

# Initialization
To start using VodBot, the program needs to be configured first. Running `vodbot init` will bring up a bunch of dialogue inputs for setting up the program with all the necessary bits. Without doing this, VodBot may exit during any command with errors about an unconfigured configuration file.

# Downloading videos
Once initialization is finished, videos can be downloaded with the `vodbot pull` or `vodbot download` command. Appending the argument `vods` or `clips` to the command will also only download the respective type of videos from Twitch, or `both` if you want to be explicit. By default, the command `vodbot pull` will download `both` types of videos.

If you'd like to get info on a specific Channel, VOD, or Clip, you can run `vodbot info <link_to_item>` and VodBot will show a table of useful information for the requested item. Usually, you'll want the ID from the table for use with VodBot.

# Preparing videos for use
Once your videos are downloaded, you will need to create a stage for them. You can do this by running `vodbot stage new <video_id>`, with the video ID being the ID of a VOD or Clip.

# Exporting/Uploading videos

