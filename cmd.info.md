`vodbot info`

Queries Twitch for information based on the link/ID provided as an argument.

## Examples:
VOD Query:
```
~ $> vodbot info https://www.twitch.tv/videos/1172062041
* VodBot 1.0.0 (c) 2020-21 Logan "NotQuiteApex" Hickok-Dickson *
Determining type... Querying VOD content for `1172062041`...
Title: `Let's make some Stuff for S&BOX! | !discord !donate` - ID: `1172062041`
Broadcaster: NotQuiteApex - notquiteapex (143417847)
Playing: s&box (91632963)
At: 2021-10-09T17:44:21Z - For: 14360 seconds
```

Clip Query:
```
~ $> vodbot info FaithfulPreciousPicklesStoneLightning-9ngsuXcSow8WNfw9

* VodBot 1.0.0 (c) 2020-21 Logan "NotQuiteApex" Hickok-Dickson *
Determining type... Querying Clip content for `FaithfulPreciousPicklesStoneLightning-9ngsuXcSow8WNfw9`...
Title: `streamer makes bluff, instantly punished for hubris` - ID: `1361734472`
Slug: `FaithfulPreciousPicklesStoneLightning-9ngsuXcSow8WNfw9`
Clipper: HylianSwordsman1 - hylianswordsman1 (174728787)      
Broadcaster: juicibit - juicibit (49227566)
Playing: League of Legends (21779)
At: 2021-10-22T00:18:06Z - For: 59 seconds - With: 9 views
```

Channel Query:
```
~ $> vodbot info https://www.twitch.tv/percy_creates

* VodBot 1.0.0 (c) 2020-21 Logan "NotQuiteApex" Hickok-Dickson *
Determining type... Querying Channel content for `percy_creates`...
Broadcaster: percy_creates - percy_creates (ID: `47384652`)
Description: hi, I'm Percy (he/him)! I do art streams sometimes, and stream horror games almost every Saturday.
Channel Created At: 2013-08-10T14:46:27.058347Z
Roles: Affiliate=False - Partner=False
```
