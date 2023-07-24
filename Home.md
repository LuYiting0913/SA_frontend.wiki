Welcome to the SA_frontend wiki!
# Team Assessment

***
This project implements a joint submission feature so that multiple students' grades can be accounted for in a single submission.

Pull request:

## Main feature


***

### Feature 1: Team size edit button for group assessment (Ground Control). (Completed)
Rationale: Enable educators to create group assessment

Changelog
* Added a column in ground control table to enable the user to customize the maximum team size for a group assessment. 
* Added an indicator for group assessment in assessment overview card. This indicator will ensure that students are promptly informed when an assessment involves group work, enabling them to prepare and collaborate accordingly.

***

### Feature 2: Teams creation button for group assessments (Team Formation). (Completed)
Rationale: Enable educators to create teams for respective group assessment

Changelog
* Added team creation button under team formation page.

Notes
* When forming a team, the user has the option to select one of the group assessments from the dropdown menu. The maximum number of students permissible in a group will be shown on the right side of the interface.
* When selecting students for a team, the user can pick individual students from the dropdown list. An error message will be shown if he user surpasses the maximum number limit specified for the team.
* The user can create multiple teams simultaneously. 
* Once students are already assigned to a group, they cannot be selected again for inclusion in another team. This restriction ensures that each student is only part of one group for each group assessment.


***

### Feature 3: Teams edit button for group assessments (Team Formation). (Completed)

