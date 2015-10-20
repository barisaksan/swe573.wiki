# Accessibility Issue Report App

## Requirements:
1. Application shall be available in Play Store
2. Application shall be compliant to mobile app accessibility standards - https://developer.android.com/guide/topics/ui/accessibility/checklist.html
3. User account creation shall be possible from the app
4. User account shall be linked to twitter account
5. There shall be a list view of issues composed of small information from selectable issues
6. The user shall have a main page of recent issues and followed issues
7. The user should be able to report a new accessibility issue via app
8. The user shall be able to tag issues with hashtags and accessibility classifications available in the app
9. The app should provide most common accessibility issues as possible tags and start with a given list
10. The user shall be able to take a photo from within the app and attach it to a issue.
11. The user shall be able to attach an external photo to an issue
12. The user shall be able to edit the location info of an issue
13. The user shall be able to add comments to any issue
14. The user shall be able to vote any issue for importance - 1 to 5 star
15. The user shall be able to follow & mark any issue to follow notifications of that issue
16. The user should be able to search and view issues based in issue location, tag, name, user and comments text
17. The user shall be able to share any issue via twitter
18. The server should daily share top issues via twitter
19. The user shall be able to mark an issue as fixed
20. The app shall notify user of nearby issues
1. Accessibility documentation shall be available via app

## Use Cases:
### Mobile user use cases:
* Create user account
* Create new issue
* Attach photo to issue
* Add comment to issue
* Rank issue
* Add location to issue
* Tag issue
* Mark issue as fixed
* Follow issue
* Share issue
* See accessibility docs
* Search issues
* See list of issues
* Select issue from list
* See main page

### Server use cases:
* Share top issues daily

### App use cases:
* Notify user of nearby issue
* Notify user of update in followed issue
* Suggest user possible tags for issue

## Sample flow (new issue):
Login -> See main page -> Create new issue -> Attach photo to issue -> Add comment to issue -> Tag issue -> Add location to issue -> Share issue

![create new accessibility issue](https://docs.google.com/uc?authuser=0&id=0B2bdwQCBx6QrWmlkbXhubklxUUU&export=download)

## Sample flow (marking an issue as fixed):
Login -> See main page -> Search issue (nearby) -> See list of issue (search results) -> Select issue from list -> Attach photo (take new photo) -> Add comment (hey people, the problem is fixed!) -> Mark issue as fixed -> Share issue (yay!)

![Mark Issue as Fixed Sequence Diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgTWFyayBJc3N1ZSBhcyBGaXhlZAoKVXNlci0-QXBwOiBTZWFyY2gAHAZzIChteSBpAAYFKQpBcHAtPlNlcnZlcjogR2V0AB0HCm5vdGUgcmlnaHQgb2YgABkIACMGIGZvcm1zIGEgbGlzABoFAEcGCgBBBgBsB0wADg4AYwVVcwBABWhvdwAWCQBoBwCBHw1sZWMAgQEHAIEIFyBEZXRhaWwAY0MAQQ4AgRoLAFoOAIJACwCCVxQAgjgNAIMHBQCCfQYAgnYMaGFyZQCBQRQADQwAgjkIVHdpdHQADg8&s=default)

## Sample flow (rank issue):
Login -> See main page -> Search issue (tag=sidewalk, location=nearby) -> See list of issue -> Select issue from list -> Add comment (serious problem!) -> Rank issue(5 star) -> Follow issue

![rank issue sequence diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgUmFuayBJc3N1ZQoKVXNlci0-QXBwOiBTZWFyY2gAEwZzIChuZWFyYnkpCkFwcC0-U2VydmVyOiBHZXQAGgcKbm90ZSByaWdodCBvZiAAGQgAIwYgZm9ybXMgYSBsaXMAGgVpAC4GAEEGAGkHTAAODgBjBVVzAEAFaG93ABYJAGgHAIEcDWxlYwCBAQcAgQgXIERldGFpbABjQwBBDgCBGgsAWg4Agj0LAIJUCwCCLw0AgmwLAIJrC0ZvbGxvdwCBORQADQ0AgmkFbGVmAIJoBQCCIAZBZnRlciBzb21lIHRpbWUAgk8OTm90aWZ5ACUFAIJJEQAXBWljYXRpb24&s=default)

## Sample flow (follow issue):
Login -> See main page -> Search issue (tag=sidewalk, location=nearby) -> See list of issue -> Select issue from list -> Follow issue -> Get Issue Update (fixed now!)

![rank issue sequence diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgUmFuayBJc3N1ZQoKVXNlci0-QXBwOiBTZWFyY2gAEwZzIChuZWFyYnkpCkFwcC0-U2VydmVyOiBHZXQAGgcKbm90ZSByaWdodCBvZiAAGQgAIwYgZm9ybXMgYSBsaXMAGgVpAC4GAEEGAGkHTAAODgBjBVVzAEAFaG93ABYJAGgHAIEcDWxlYwCBAQcAgQgXIERldGFpbABjQwBBDgCBGgsAWg4Agj0LAIJUCwCCLw0AgmwLAIJqDGhhcmUAgTgUAA0MAIIwCFR3aXR0AA4P&s=default)