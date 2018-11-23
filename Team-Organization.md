## 1. Developement IDE

- Back : Eclipse (Che maybe ?)
- Front : VSCode

## 2. Git Flow step

#### Overview

Initialy, we have the following branches :
- develop: development of the current sprint.
- master: stable version.
- release: where we merge the finished sprint.

#### New ticket

- New branch from develop named "features/[id du ticket]".
- Dev, test, code review etc. (according to the Definition of Done).
- Merge develop branch in your current branch.
- Merge/Pull request on develop branch.

#### Find bug on release branch

- New branch from release named "hotfix".
- Dev, test, code review etc. (according to the Definition of Done).
- Merge/Pull request on release.

## 3. Definition of Done

- Implemented.
- Tested (unit, integration ?).
- Documented (Javadoc).
- Review and validated.

## 4. Agile board organization

- Backlog
- To Do
- In Progress
- To Review
- Done
- Closed

## 5. Calendar organization

Since the project last only one week, we agreed on the following organization : 
- For us, 1 day is 1 agile week. 
- So one sprint -> 2 weeks.
- 1/2 day is an agile day --> daily meeting at the beginning of every 4 hours.