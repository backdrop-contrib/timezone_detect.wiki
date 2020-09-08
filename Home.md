Welcome to the timezone_detect wiki!

## BENEFITS

The setting of user timezones is often fraught with confusion and frustration.

To start with, some users will never update their timezone settings manually, 
even when prompted  to do so at every login; I know this from experience running 
a large website where timezone settings  are an important factor. These same 
users will sometimes complain about confusions caused by incorrect timezone 
settings, though they have not bothered to update their accounts. 

The users who DO follow through on updating their timezone settings are often 
confused about which timezone they inhabit, and which timezone they should 
select--even when provided with a map to click on. The Olson timezone codes 
(e.g. "America/Chicago") are not immediately obvious to everyone, and some users 
are confused when they do not see their particular city listed as an option.

This module mitigates these kinds of issues by setting a sane "best guess" 
default timezone for every user at first login, so that you can:

- Be confident that dates and times are always displayed correctly for all      
  users.
- Carry out time-sensitive cron tasks at the best time for all users (e.g.      
  updating credits overnight, sending out emails in the morning).
- Avoid the common confusions that arise when people attempt to set their       
  timezones manually.


## LIMITATIONS

This module has all the limitations of Javascript timezone detection, and the 
`jsTimezoneDetect` library: It will not work for users who have Javascript 
disabled, it does not do geo-location, and does it care very much about 
historical time zones. 

All of that being said, `jsTimezoneDetect` will generally provide good "best 
guess" timezone detection for most users. It accounts for daylight savings time, 
and almost always selects a timezone that can be used equivalently to the user's 
actual timezone, if not actually the same IANA ID.


## JAVASCRIPT TIMEZONE DETECTION COMPARED TO OTHER METHODS

In creating this module the original author did a decent bit of research while attempting to find 
the best possible method for automatic timezone detection for web users; they were 
open to alternative solutions (such as IP-based and browser-based geolocation 
methods), and considered a wide variety of libraries, APIs, and web services. 
In the end they determined that Javascript detection was best for their needs despite 
its limitations, primarily because:

- IP-based geolocation methods break down for users who are behind a proxy, 
using a VPN, or are in a region that has recently changed timezones (or for 
users on border areas in low population regions, where geolocation data may be 
sparse and inconsistent).

- Browser-based geolocation, while often very accurate (since it takes multiple 
factors into account), is not silent: the user must pass a browser alert and 
click a button to "allow access to your location," which many users are loath 
to do.

The biggest downfall of the Javascript method is that it will often pick an 
"equivalent timezone" rather than the user's "actual" IANA timezone code (so 
"America/Chicago" may be chosen for a user instead of "America/Winnipeg", for 
instance, which are for all intents and purposes, equivalent timezones).
