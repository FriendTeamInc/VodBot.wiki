A page for miscellaneous things about VodBot that might be useful!

# Setting up uploading
VodBot does not provide mechanisms to upload to YouTube without any setup. This section will describe some of the necessary steps to set up VodBot's upload capabilities, which is gonna seem pretty advanced. Don't worry though, once the necessary files are downloaded and put away it'll be smooth sailing.

TODO

# Raw Chat Format
VodBot stores chatlogs in a specific format with the extension `.chat` that (in theory) should be relatively small and easy to compress. While not intended to be human readable, certain aspects can be read relatively easily. This section describes how the file is formatted for use in other programs. Each `.chat` file is delimited by newline characters, null characters, and semicolons.

The first line is the preamble, and describes each unique chat user, with their display name and color. Each user in the preamble is delimited by null characters and info about each user is delimited by a semicolon. The order of the users in the preamble corresponds to an index that gets used in every chat message to indicate which user said what.

Every line after the preamble is a message with info; an offset from the start of the stream in seconds, an integer describing the state of the message (published = 0, unpublished = 1, pending review = 2, possible spam = 3, and deleted = 4), an integer describing what user said the message (from preamble), and the message itself. Each element just described is delimited by a semicolon, and is in the same order every line.