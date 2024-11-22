This page serves as a guide for some aspects of code management, in this way, our repository will be cohesive and homogeneous.

## Commits
We will follow a similar approach to the standard [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/). It allows a clear and quick way of writing a commit message. The structure is the following:

```
<type>: <commit message> [Ref #X | Closes #X] 
```
The type can be:
* fix: a commit to patch a bug in the code. 
* feat: a commit that introduces a new feature to the code. 
* test: if we add or fix tests.
* ci: the change affects configuration files and scripts related to continuous integration.
* docs: when only documentation is modified.

The commit message must be a summary of the changes made, in english and _Ref_ references a specific issue in Github while _Closes_ signals that the commit closes the issue.

## Branches
Any type of branch must always be linked with an existing issue.

### Feature branch
Any new feature-inducing branches must always be created from _develop_. The naming convention will be the following:
```
<type>/<WI-number[1-6]>-<name-of-the-WI>
```
Allowed types:
* feat: for new features.
* fix: to fix bugs
* docs: to add or modify documentation

For example, let's say there needs to be a new branch for the Work Item #6 called "Crud notepad", then the name should be something like `feat/WI6-notepad`.