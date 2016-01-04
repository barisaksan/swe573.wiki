# Design Specification

## Package Diagram

The application is made of 3 main packages:
* Accessibility Violations Server
* Accessibility Violations Mobile App
* Accessibility Violations Admin Web App

![package diagram](https://raw.githubusercontent.com/barisaksan/swe573/master/diagrams/package_diagram.png)

## Activity Diagram - Report New Violation

The basic and must have functionality of the app is to create a new violation report. The below activity diagram explains which actions will be taken throughout a new violation creation.

![report new violation](https://raw.githubusercontent.com/barisaksan/swe573/master/diagrams/activity_diagram_report_violation.png)

## Sequence Diagram - Report New Violation
Login -> See main page -> Get nearby violations -> See list of violations -> Select new violations button -> Enter violation details -> Create violation

![report new violation]
(https://raw.githubusercontent.com/barisaksan/swe573/master/diagrams/sequence_diagram_create_issue.png)

## Sequence Diagram - Marking Violation Fixed
Login -> See main page -> Get nearby violations -> See list of violations -> Select violations from list -> Attach photo (take new photo) -> Add comment (hey people, the problem is fixed!) -> Mark issue as fixed -> Share issue (yay!)

![Mark Issue as Fixed Sequence Diagram](http://plantuml.com/plantuml/png/bLFBReCm4BpxA_RQ0p-G0vTKbIhrSI3fVGKBhEhOoDuqxT_NO4fA0cvwmfPdPcUMNM7H1C_etk7H-oC1UdZWJwgKmbAiWxqdfpfqmYLtQ0Iscid86rkDmjOyiGyNEYsY2ZQDfWcxW2l8VP2R40MXAziqPjzLA6d8jaNJq8iLhlcFWYswW8XPToSMcMwl4epqyRrI_IVBLwDl81g7mnTmtqP_frR1MRuIUb8vXcgZZZ9M21mthO2j8S5SV83QkeC711tAzmAZwWey6N7_ozKD_T1K2g29Z5Gt4gEoWNlsdSQngnVDI18JZr15KGz-S4bLb8UA15dFqwt83nl3FnjJ3nkJ85pzyt68GrU7mzp0MNAPTQKsd_SDx5hsesGu70VMbTYSbENdURyK-9UNk54tUeZWB1ytRxdmDm00)
