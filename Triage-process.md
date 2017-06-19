For transparency, the following is a brief outline of the process NV Access is following for issue triage. If you would like to help with the triage process (which is an excellent way to make a contribution to NVDA) please refer to [issue triage help on the wiki](https://github.com/nvaccess/nvda/wiki/Issue-triage-help)

For a list of issues still requiring triage: 
["is:issue is:open -label:feature -label:p1 -label:p2 -label:p3 -label:p4 -label:blocked sort:updated-desc"](https://github.com/nvaccess/nvda/issues?q=is%3Aissue+is%3Aopen+-label%3Afeature%20-label%3Ap1+-label%3Ap2+-label%3Ap3+-label%3Ap4+-label%3Ablocked+sort%3Aupdated-desc)

We differentiate between the priority for bugs (labelled "bug") and new features (labelled "feature"). Typically we try to group new features into a project of related work. We should try to ensure that new features are well defined before applying the "feature" label.

Bugs/regressions are given priorities based on an estimate of their severity, impact and implementation cost:

- P1 issues are typically crashes or sever errors that should be fixed immediately.
- P2 issues should be among the next issues fixed. Try to start on the oldest of these issues.
- P3 issues are less likely to get fixed, we hope to get to them "one day". However if something changes (severity/impact/cost) the priority can be reassessed.
- P4 issues probably won't be worked on by NV Access, however we will be happy to provide implementation guidance and accept a Pull Request.