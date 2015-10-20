# Accessibility Violations Tracker

## Requirements:
1. Application shall be available in Play Store
2. Application shall be compliant to mobile app accessibility standards - https://developer.android.com/guide/topics/ui/accessibility/checklist.html
3. User account creation shall be possible from the app
4. User account shall be linked to twitter account
5. There shall be a list view of violations composed of small information from selectable violations
6. The user shall have a main page of recent violations and followed violations
7. The user should be able to report a new accessibility violations via app
8. The user shall be able to tag violations with hashtags and accessibility classifications available in the app
9. The app should provide most common accessibility violations as possible tags and start with a given list
10. The user shall be able to take a photo from within the app and attach it to a violations.
11. The user shall be able to attach an external photo to an violations
12. The user shall be able to edit the location info of an violations
13. The user shall be able to add comments to any violations
14. The user shall be able to vote any violations for importance - 1 to 5 star
15. The user shall be able to follow & mark any violation to follow notifications of that violation
16. The user should be able to search and view violations based in violation location, tag, name, user and comments text
17. The user shall be able to share any violation via twitter
18. The server should daily share top violation via twitter
19. The user shall be able to mark an violation as fixed
20. The app shall notify user of nearby violations
1. Accessibility documentation shall be available via app

## Use Cases:
### Mobile user use cases:
* Create new violation
* Add comment and photo
* Rank violation
* Tag violation
* Mark violation as fixed
* Follow violation
* See accessibility docs
* Search violations
* Share violation

![user use case diagram](http://yuml.me/528d45a1.svg)

### Server use cases:
* Share top violations daily

### App use cases:
* Notify user of nearby violation
* Notify user of update in followed violation
* Suggest user possible tags for violation

## Sample flow (create new violation):
Login -> See main page -> Create new violation -> Attach photo to violation -> Add comment to violation -> Tag violation -> Add location to violation -> Share violation

![create new accessibility issue](https://docs.google.com/uc?authuser=0&id=0B2bdwQCBx6QrWmlkbXhubklxUUU&export=download)

## Sample flow (marking an violation as fixed):
Login -> See main page -> Search issue (nearby) -> See list of issue (search results) -> Select issue from list -> Attach photo (take new photo) -> Add comment (hey people, the problem is fixed!) -> Mark issue as fixed -> Share issue (yay!)

![Mark Issue as Fixed Sequence Diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTWFyayBJc3N1ZSBhcyBGaXhlZAoKVXNlci0-QXBwOiBTZWFyY2gAHAZzIChteSBpAAYFKQpBcHAtPlNlcnZlcjogR2V0AB0HCm5vdGUgcmlnaHQgb2YgABkIACMGIGZvcm1zIGEgbGlzABoFAEcGCgBBBgBsB0wADg4AYwVVcwBABWhvdwAWCQBoBwCBHw1sZWMAgQEHAIEIFyBEZXRhaWwAY0MAQQ4AgRoLAFoOAIJACwCCVxQAgjgNAIMHBQCCfQYAgnYMaGFyZQCBQRQADQwAgjkIVHdpdHQADg8&s=default)

## Sample flow (rank violation & get notification):
Login -> See main page -> Search violation (tag=sidewalk, location=nearby) -> See list of violations -> Select violation from list -> Add comment (serious problem!) -> Rank violation(5 star) -> Follow violation -> Get notified of violation changes (violation is fixed!)

![rank issue sequence diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgUmFuayBJc3N1ZQoKVXNlci0-QXBwOiBTZWFyY2gAEwZzIChuZWFyYnkpCkFwcC0-U2VydmVyOiBHZXQAGgcKbm90ZSByaWdodCBvZiAAGQgAIwYgZm9ybXMgYSBsaXMAGgVpAC4GAEEGAGkHTAAODgBjBVVzAEAFaG93ABYJAGgHAIEcDWxlYwCBAQcAgQgXIERldGFpbABjQwBBDgCBGgsAWg4Agj0LAIJUCwCCLw0AgmwLAIJrC0ZvbGxvdwCBORQADQ0AgmkFbGVmAIJoBQCCIAZBZnRlciBzb21lIHRpbWUKT3RoZXIAFwUAgyYKTWFyAINkByBhcyBGaXhlZACCdw5Ob3RpZnkATQUAgnERABcFaWNhdGlvbg&s=default)