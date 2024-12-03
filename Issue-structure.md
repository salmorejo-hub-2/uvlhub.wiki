This page will show the structure we follow when creating new issues

## Issue naming, types and priority
When naming a task the title should contain the number of the Work Item describes or is related to and the name of the work item or issue, in Salmorejo Hub 2 we do 2.X for the Work Item number being X the specific number. If it's not related to any work item, the number is skipped. In case it's a bug that needs fixing, describe the steps necessary to reproduce it. 
Then a priority and type is defined following these criteria:

> Priorities: 
Can be added in the title as _#priority: type_ or labeled as _P[0-2]_ in the Github project.
* Critical: top priority, needs to be solved in the next 3 days. `(#priority: critical / P0)`
* Medium: solve it in less than a week. `(#priority: medium / P1)`
* Low: it can be solved whenever. `(#priority: low / P2)`

> Types:
Can be added in the title as _#type_ or labeled in the Github project.
* Incidence: something broke or needs to be fixed. `(#incidence / label: bug)`
* Documentation: there is a need for a documentation on something. `(#documentation / label: documentation)`
* Material: Request for an integration of material from another issue needed to progress. `(#material / label: material)`
* Task: work item or any new feature that needs to be done. `(#enhancement / label: enhancement)`

