# Design Specification

## Sample flow (create new violation):
Login -> See main page -> Create new violation -> Attach photo to violation -> Add comment to violation -> Tag violation -> Add location to violation -> Share violation
![create new accessibility issue](https://docs.google.com/uc?authuser=0&id=0B2bdwQCBx6QrdFp5di1wUEpJS0E&export=download)

## Sample flow (marking an violation as fixed):
Login -> See main page -> Search issue (nearby) -> See list of issue (search results) -> Select issue from list -> Attach photo (take new photo) -> Add comment (hey people, the problem is fixed!) -> Mark issue as fixed -> Share issue (yay!)

![Mark Issue as Fixed Sequence Diagram](http://plantuml.com/plantuml/png/bLFBReCm4BpxA_RQ0p-G0vTKbIhrSI3fVGKBhEhOoDuqxT_NO4fA0cvwmfPdPcUMNM7H1C_etk7H-oC1UdZWJwgKmbAiWxqdfpfqmYLtQ0Iscid86rkDmjOyiGyNEYsY2ZQDfWcxW2l8VP2R40MXAziqPjzLA6d8jaNJq8iLhlcFWYswW8XPToSMcMwl4epqyRrI_IVBLwDl81g7mnTmtqP_frR1MRuIUb8vXcgZZZ9M21mthO2j8S5SV83QkeC711tAzmAZwWey6N7_ozKD_T1K2g29Z5Gt4gEoWNlsdSQngnVDI18JZr15KGz-S4bLb8UA15dFqwt83nl3FnjJ3nkJ85pzyt68GrU7mzp0MNAPTQKsd_SDx5hsesGu70VMbTYSbENdURyK-9UNk54tUeZWB1ytRxdmDm00)

## Sample flow (rank violation & get notification):
Login -> See main page -> Search violation (tag=sidewalk, location=nearby) -> See list of violations -> Select violation from list -> Add comment (serious problem!) -> Rank violation(5 star) -> Follow violation -> Get notified of violation changes (violation is fixed!)

![rank issue sequence diagram](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgUmFuayBJc3N1ZQoKVXNlci0-QXBwOiBTZWFyY2gAEwZzIChuZWFyYnkpCkFwcC0-U2VydmVyOiBHZXQAGgcKbm90ZSByaWdodCBvZiAAGQgAIwYgZm9ybXMgYSBsaXMAGgVpAC4GAEEGAGkHTAAODgBjBVVzAEAFaG93ABYJAGgHAIEcDWxlYwCBAQcAgQgXIERldGFpbABjQwBBDgCBGgsAWg4Agj0LAIJUCwCCLw0AgmwLAIJrC0ZvbGxvdwCBORQADQ0AgmkFbGVmAIJoBQCCIAZBZnRlciBzb21lIHRpbWUKT3RoZXIAFwUAgyYKTWFyAINkByBhcyBGaXhlZACCdw5Ob3RpZnkATQUAgnERABcFaWNhdGlvbg&s=default)