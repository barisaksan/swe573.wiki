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
 1. ramps
 1. stairs
 1. doors
 1. elevators
 1. corridors
 1. floor level differences
 1. grids and spaces in floor
 1. bumps
 1. car park
 1. bus stop
 1. urban furniture
 1. lighting
 1. colors
 1. communication tools
 1. electric switch and socket
 1. fire safety
 1. signs
   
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
* Share fixed violation
* Notify users of issue updates

### Admin use cases:
* Edit violation
* Delete violation
* See statistics
