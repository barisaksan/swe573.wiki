## Requirements:
### Mobile Application Requirements
1. Application shall be compliant to mobile app accessibility standards - https://developer.android.com/guide/topics/ui/accessibility/checklist.html
1. User account creation shall be possible from the app
1. User account shall be linked to twitter account
1. There shall be a list view of violations
1. The user shall have a main page of recent violations and followed violations
1. The user shall be able to report new accessibility violations from app
1. Accessibility type, photo, location and description shall be mandatory in a new violation
1. Selected accessibility type properties depending on the type shall be mandatory in a new violation (such as ramp angles)
1. The user shall be able to calculate ramp angle from the app
1. The user shall be able to add and edit tags of violations
1. The user shall be able to add and edit photos of violations
1. The user shall be able to add and edit descriptions of violations
1. The user shall be able to add and edit their own comments of violations
1. The user shall be able to edit the location info of violations
1. The user shall be able to rate violations for importance - 1 to 5 star
1. The user shall be able to follow violations to get notifications about violations
1. The user should be able to search and view violations based in violation description, location, tag, name, user, comments
1. The user shall be able to share violations via twitter
1. The user shall be able to mark violations as fixed
1. The user shall receive notifications of nearby violations
1. The user shall be able to access Accessibility documentation via app
1. The following accessibility types shall be available in the app:
 1. rampalar
 1. merdivenler
 1. kapilar
 1. asansor
 1. koridorlar
 1. zeminde seviye farkliliklari
 1. izgara ve bosluklar
 1. engel ve cikintilar
 1. yuzey kaplamasi
 1. araba park yeri
 1. otobus duraklari
 1. sehir mobilyalari
 1. aydinlatma
 1. renkler
 1. iletisim araclari
 1. anahtar ve prizler
 1. yangin emniyeti
 1. isaret ve tabelalar
   
### Violations Server Requirements
1. The server should daily share top violation via twitter
1. The server should serve a public REST API for statistics purposes

### Admin Interface Requirements
1. Admin should be able to use a web interface
1. Admin should be able to edit violations
1. Admin should be able to delete violations
1. Admin should be able to view statistics
 
## Use Cases:
### Mobile App use cases:
* Create new violation
* Add comment and photo
* Rank violation
* Tag violation
* Mark violation as fixed
* Follow violation
* See accessibility docs
* Search violations
* Share violation
* See nearby violation notification
* See followed violation updated notification
* Calculate ramp angle
![user use case diagram](http://yuml.me/528d45a1.svg)

### Server use cases:
* Share top violations daily

### Admin use cases:
* Edit violation
* Delete violation
* See statistics

## Sample flow (create new violation):
Login -> See main page -> Create new violation -> Attach photo to violation -> Add comment to violation -> Tag violation -> Add location to violation -> Share violation

![create new accessibility issue](https://docs.google.com/uc?authuser=0&id=0B2bdwQCBx6QrWmlkbXhubklxUUU&export=download)

## Sample flow (marking an violation as fixed):
Login -> See main page -> Search issue (nearby) -> See list of issue (search results) -> Select issue from list -> Attach photo (take new photo) -> Add comment (hey people, the problem is fixed!) -> Mark issue as fixed -> Share issue (yay!)

![Mark Issue as Fixed Sequence Diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTWFyayBJc3N1ZSBhcyBGaXhlZAoKVXNlci0-QXBwOiBTZWFyY2gAHAZzIChteSBpAAYFKQpBcHAtPlNlcnZlcjogR2V0AB0HCm5vdGUgcmlnaHQgb2YgABkIACMGIGZvcm1zIGEgbGlzABoFAEcGCgBBBgBsB0wADg4AYwVVcwBABWhvdwAWCQBoBwCBHw1sZWMAgQEHAIEIFyBEZXRhaWwAY0MAQQ4AgRoLAFoOAIJACwCCVxQAgjgNAIMHBQCCfQYAgnYMaGFyZQCBQRQADQwAgjkIVHdpdHQADg8&s=default)

## Sample flow (rank violation & get notification):
Login -> See main page -> Search violation (tag=sidewalk, location=nearby) -> See list of violations -> Select violation from list -> Add comment (serious problem!) -> Rank violation(5 star) -> Follow violation -> Get notified of violation changes (violation is fixed!)

![rank issue sequence diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgUmFuayBJc3N1ZQoKVXNlci0-QXBwOiBTZWFyY2gAEwZzIChuZWFyYnkpCkFwcC0-U2VydmVyOiBHZXQAGgcKbm90ZSByaWdodCBvZiAAGQgAIwYgZm9ybXMgYSBsaXMAGgVpAC4GAEEGAGkHTAAODgBjBVVzAEAFaG93ABYJAGgHAIEcDWxlYwCBAQcAgQgXIERldGFpbABjQwBBDgCBGgsAWg4Agj0LAIJUCwCCLw0AgmwLAIJrC0ZvbGxvdwCBORQADQ0AgmkFbGVmAIJoBQCCIAZBZnRlciBzb21lIHRpbWUKT3RoZXIAFwUAgyYKTWFyAINkByBhcyBGaXhlZACCdw5Ob3RpZnkATQUAgnERABcFaWNhdGlvbg&s=default)