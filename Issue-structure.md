This page will show the structure we follow when creating new issues

## Issue naming, types and priority
When naming a issue the title should contain the number of the Work Item describes and the name of the work item or issue. If it's not a work item, the number is skipped. In case it's a bug that needs fixing, describe the steps neccesary to reproduce it. 
Then a priority and type is defined following this criteria:

> Priorities: 
Can be added in the title as _#priority: <type>_ or labeled as _P[0-2]_ in the github proyect.
* Critical: top priority, needs to be solve in the next 3 days. `(#priority: critical / P0)`
* Medium: solve it in less than a week. `(#priority: medium / P1)`
* Low: it can be solved whenever. `(#priority: low / P2)`

> Types:
Can be added in the title as _#<type>_ or labeled in the github proyect.
* Incidence: something broke or needs to be fixed. `(#incidence / label: bug)`
* Documentation: there is a need for a documentation on something. `(#documentation / label: documentation)`
* Material: Request for an integration of material from another issue needed to progress. `(#material / label: material)`
* Task: work item that needs to be done. `(#enhancement / label: enhancement)`



