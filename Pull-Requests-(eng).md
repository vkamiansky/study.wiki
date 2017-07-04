_Pull requests theory as originally developed_

### Naming Pull Requests

It is advised to use a combination of Jira story number and a short description in pull request names. The description of a pull request should contain a link to the Jira story it is related to or a problem issue it solves. It may contain additional comments.

Example of correct pull request name:

**NPB-3 md3 conversion**


Example of correct pull request description:
> https://domain.atlassian.net/browse/AAA-3

> replaces pr #55

### Decorating Pull Requests With Labels

The labels used to decorate pull requests can be divided into following groups:

* Domain labels (what part of application it affects?): e.g. `migration tool`, `web`, `export`, `reports`,...
* Topic labels (what's it about?): e.g. `invoices`, `demographics`, `Shexie`, `scheduler`,...
* Attention drawing labels (what is grave about it?): e.g. `>3 iter`, `>5 iter`, `>10 iter`, `coding style`,...
* Situation labels (what makes us treat it differently?): e.g. `critical`, `external block`, `db`, `high priority`,...

The more accurate the labeling of pull requests the easier it is to find one or to keep the statistics. 

Some special labels are explained below:

`external block` - the work on pull request cannot be proceeded before something outside the scope of the pull request happens. The use of this label should always be followed by a comment explaining what must happen to unblock the pull request.

`>n iter` - The first iteration starts when the reviewer creates the initial review comment. It ends after the developer makes changes addressing the problems discovered in the first review. The review comment for each iteration should start with the text 'Iter N:' where N is the number of the iteration it opens. Iteration N (where N>1) starts when the reviewer creates a review comment with subcomments related to the code changed by the developer in iteration N-1. Iteration 4 starts with decorating the pull request with the label `>3 iter`. The labels `>5 iter` and `>10 iter` open iterations 6 and 11 respectively.

`question` - signals that a new iteration cannot be started because the review depends on clearing some technical details. In this case, the question is asked in the review with mentioning the developer it is addressed to and the label `question` is applied.

`>n day gap` - The time passing from the start of an iteration to the change in code (or from a question to a reply) is called a gap. Whenever the gap reaches a period of 1 or 3 days the pull request must be decorated with the respective label.

### Adding Milestones

Milestones should always be attached to pull requests together with domain and topic labels immediately on creation. They should be managed according to the prescribed procedures with respect to the project's sprint timeline.

### Referencing Issues

Whenever a block of code breaks an accepted practice the comment pointing out the fact should reference the respective  practice issue.

Example:
> There is a typo in code. Spell check advised. See issue #108

If a pull request is blocked by a problem issue, the issue has to be referenced in the comment following the `external-block` labeling notification.

Example:

>`vkamiansky` added `external block` label

> This pr is blocked by issue #125

### Reviewing Code Locally

It is a requirement that the changes a pull request introduces into the codebase be subjected to a final check. The final check includes running all tests in project and applying code cleanup to at least the files affected by the pull request.

To do that the pull request code has to be checked out as a local branch through the use of the following git commands.

`git fetch origin pull/[pull request number]/head:pr[pull request number]`

`git checkout pr[pull request number]`

Example:

`git fetch origin pull/109/head:pr109`

`git checkout pr109`

### Naming Merge Commits

When finally merging the changes proposed in the pull request it is a requirement that the text of the merge commit be composed properly. This way it would be easier to find a commit related to a specific Jira story, keyword and/or pull request number.

The proposed format is:

`[JIRA-STORY-NUMBER-IN-UPPERCASE] (#[pull request number]) [short description keywords]`

Example:

`AAA-92 (#57) api recalls`

If the pull request solves a GitHub issue, the merge commit should be named accordingly. It may or may not contain a Jira item number.

The proposed format is:

`issue #[issue number] [JIRA-STORY-NUMBER-IN-UPPERCASE-IF-AVAILABLE] (#[pull request number]) [short description keywords]`

Example:

`issue #125 (#126) fix UpdateOnGFertilityConsult`

### Using Intermediate Base Branches

It is a flexible solution to use an intermediate branch as a base for pull requests. Rather than merging pull requests directly into `master` or `stage`, pull requests can be merged into a branch created from `stage`. This way the branch can be used to deliver hot fixes to `stage` and help grouping pull requests based on desired criteria (e.g. subteam, domain,...).

The intermediate branch should have `stage` merged into it each time new code is pushed to `stage`.

When merging pull requests to an intermediate branch using the option 'Squash and Merged' is advised. The merge commit should be named according to the rules described in the section _Naming Merge Commits_ and the comment should be left empty.

The intermediate branch should not be merged into `stage` directly unless when a hot fix is being applied. The intermediate branch should be merged into `master` after each pull request merge. When merging the intermediate branch to `master` or 'stage', the Source Tree option 'commit merge immediately (if no conflicts)' should be unchecked and the merge commit should be named the following way:

from '[intermediate-branch-name]': `[JIRA-STORY-NUMBER-IN-UPPERCASE] (#[pull request number]) [short description keywords]`

Example:

`from 'stage-api-pull-requests': AAA-92 (#57) api recalls`

### Issues

GitHub issues can be used under the following scenarios:

* Practice issue (something to keep in mind): If a mistake is made which springs from a failure to observe an undocumented but accepted project-, domain- or topic-wide technical practice, the practice should be described in the form of an issue. Such issues will have no milestone because they are always appropriate and they will have no assignee because they are relevant for all team members.
* Problem issue (something to solve): If the existing code needs an improvement unrelated to any specific Jira item or there is an important technical question unrelated to any particular pull request, the problem may be described as an issue.  A problem issue must have a milestone marking the sprint during which it is expected to be resolved. It may be assigned to a person taking up responsibility for fixing the issue. Usually, a problem issue is resolved by a code change merged through the use of a pull request. Such pull request should mention reference the issue it resolves.  When a problem is resolved the respective issue should be closed.

Issues are labeled according to the same rules as pull requests.

### Milestones

Milestones are used to place pull requests and problem issues in a certain scope and timeframe. 

Milestones are related to the project's Jira sprints and should be maintained in order to manage pull requests and issues effectively, figure about their place in the project's timeline, keep statistics.

Whenever the a new sprint starts, a new milestone should be created with the new sprint number as its name. Then all pull requests and issues that will not be delivered as hot fixes should be upgraded to the new milestone. As soon as all hot fixes and pull requests from the finished sprint are closed, the milestone of the old sprint should also be closed. 

### Projects

GitHub projects are used to organize current activities in subteams. Each subteam has a project with an appropriate name and description.

The activities managed in projects include reviewing pull requests and fixing problem issues.

Each project has the following columns showing the state of pull requests and issues currently managed by the members of the respective subteam.
* In Review: Whenever an assignee starts reviewing a pull request which happens each time before the start of a new iteration they add the card of the pull request to this column.
* Changes Needed: Each iteration starts with a 'changes needed' review comment with code line subcomments. Whenever a new iteration starts the assignee should move the respective pull request card to this column.
* Ready For Merge: Whenever a review ends with no code change requirements and no obstacles to merging it which would be obvious to the assignee, the respective card should be moved to this column. Then the pull request link is submitted to the architect/subteam leader acceptance. If it passes the acceptance, the pull request is merged and removed from the project.
* Blocks And Issues: Whenever a pull request is blocked (due to an external block or a question), or a problem issue resolution process is started by a member of the subteam, the respective card is moved to this column. When a problem issue is closed it should be removed from the project.

### Adoption Roadmap

The adoption of the pull requests methodology can be typically characterized as passing through the following stages. The stages below can be used when deciding which features to learn about and use first if it is decided that using the suggested workflow is advisable.

1. (You can see my pull requests) Pull requests are used to merge code into `master`. Name and description is chosen correctly for pull requests. Merge commits are named properly.
2. (You can see what my pull requests are about) Domain and topic labels are attached to pull requests. Milestones are managed properly in pull requests. Pull requests are assigned to reviewers. 
3. (You can see the progress in my pull request) The iteration workflow is used when reviewing pull requests. Practice issues are referenced in subcomments. Problem issues are managed properly. Attention drawing labels are used in pull requests.
4. (You can see what's going on in my subteam) Projects are used to manage current pull-request or issue activities in subteams. Situation labels are used in pull requests.
5. (You can see all contributions by my subteam) Intermediate branches are used with proper naming.

