This page defines the rules to follow when doing a pull request in main or to the organization's main repository.

## Naming rules
The structure of a _Pull Request_ should be:

```
<type>/WI[1-6] [name] [Ref #X | Close #X] 
```
The type can be:
* type: must be the same type as the branch is gonna be merged or CI if it's an integration between the main repository and this repository. 
* WI: number of the work item related to the pull request, if it's not related to one this part is skipped.
* name: name of the WI or the issue the branch is related. 
* Ref/Close: links the pull request to the related issue (only if the issue is in this repo and not in the upstream) and if this merge closes it.

## Review and test
The Pull Request must contain the changes the branch has and must pass all automatic test and must be confirmed by another member before merging. In the case that the added changes don't have any connection with other active modules (such as changes in workflows) then the Pull request is allowed to bypass these restrictions.
