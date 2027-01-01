---
parent: How We Deliver
---

# Code Review
A guide for reviewing code and having your code reviewed.

> Peer code reviews are the single biggest thing you can do to improve your code - [Jeff Atwood](https://blog.codinghorror.com/code-reviews-just-do-it/)

# Purpose
Code review is an important part of a team's development process. It helps to:

* disseminate knowledge about the codebase/technology/techniques across teams
* increase awareness of the features being developed
* provide opportunities to educate junior engineers (actually all engineers)
* find alternative solutions to problems
* catch poor architectural decisions and bugs
* develop a sense of team ownership of the code (no more his/her code)

When doing code reviews, **the process is as important as the result**, therefore, some guidelines are presented below to help improve the process of code review.

# Everyone
* Accept that many programming decisions are opinions. Discuss tradeoffs, which
you prefer, and reach a resolution quickly.
* Ask questions; don't make demands. ("What do you think about naming this
`:user_id`?")
* Ask for clarification. ("I didn't understand. Can you clarify?")
* Avoid selective ownership of code. ("mine", "not mine", "yours")
* Avoid using terms that could be seen as referring to personal traits. ("dumb",
"stupid"). Assume everyone is attractive, intelligent, and well-meaning.
* Be explicit. Remember people don't always understand your intentions online.
* Be humble. ("I'm not sure - let's look it up.")
* Don't use hyperbole. ("always", "never", "endlessly", "nothing")
* Don't use sarcasm.
* Talk in person if there are too many "I didn't understand" or "Alternative
solution:" comments. Post a follow-up comment summarizing offline discussion.

# Having Your Code Reviewed
* Review your code before anybody else.
* Write [commit messages](https://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html) that explain why the change is needed.
* Fill in the relevant sections of the pull request template. If the description is blank, copy the [Open Learning template](https://github.com/mitodl/.github/blob/main/.github/pull_request_template.md).
* Give the reviewer a way to reproduce the problem. Include any setup, the steps to follow, and what they should see before and after the change.
* Annotate your code reviews. Add comments anywhere that you feel will help the reviewer understand your code.
* Be grateful for the reviewer's suggestions. ("Good call. I'll make that
change.")
* Don't take it personally. The review is about the code, not you.
* Explain why the code exists. ("It's like that because of these reasons. Would
it be more clear if I rename this class/file/method/variable?")
* Seek to understand the reviewer's perspective.
* Respond to every comment. If you can't or won't change something, let the reviewers know why.
* Wait to merge the branch until someone has :+1:'d your PR and Continuous Integration
tells you the test suite is green in the branch.
* Merge once you feel confident in the code and its impact on the project.
* Delete the backing branch.

# Reviewing Code
* Code review often and for short sessions. The effectiveness of code review drops after around an hour. Set aside time throughout your day to coincide with breaks in order to not disrupt your flow.
* Review at least part of the code, even if you can't do all of it. If you can't do all of it, comment on the PR to indicate this, so the author can get a full review.
* Review the right things, let tools to do the rest. Don't focus on reviewing things that can be reviewed by tools (e.g. eslint, pylint, etc). If the tools don't provide good feedback, change the config or improve the tools.

Understand why the code is necessary (bug, user experience, refactoring). Then:

* Communicate which ideas you feel strongly about and those you don't.
* Identify ways to simplify the code while still solving the problem.
* If discussions turn too philosophical or academic, move the discussion offline. In the meantime, let the
author make the final decision on alternative implementations.
* Offer alternative implementations, but assume the author already considered
them. ("What do you think about using a custom validator here?")
  * If possible, use GitHub's suggestion feature to propose specific changes to a line or two of code.
  * If you want to propose a complex alternative, discuss with the author first, then consider opening a PR with your changes that targets the PR you are reviewing. Don't add commits directly to the branch you are reviewing. This helps to prevent misunderstandings and merge conflicts.
* Seek to understand the author's perspective.
* Sign off on the pull request with a :thumbsup: or "Ready to merge" comment... always!
* Compliment/reinforce good practices.

Some suggestions of things to look for when reviewing code:

* Does the code work? Does it perform its intended function, the logic is correct etc.
* Is all the code easily understood? Is code unnecessarily complex ?
* Can variable/method names be improved?
* Are classes/files/methods becoming too large? Should they be split into smaller pieces?
* Does it conform to the agreed coding conventions?
* Is there any redundant or duplicate code? Is the code as modular as possible?
* Could the design of the solution be improved (e.g. single responsibility principle, open/closed principle) ?
* Is the code testable? (i.e. class design is such that you can easily mock dependencies, etc)
* Are there tests? It's not enough to be testable, code should be tested.
* Things related to your area of expertise

Keep a short [review checklist](https://kevinlondon.com/2015/05/05/code-review-best-practices/) for problems you often see. For a bug fix, can you get the new test to fail on the original code for the reason described in the ticket?

# Links

* [Implementing a Strong Code Review Culture](https://www.youtube.com/watch?v=PJjmw9TRB7s) inspired this guide.
* Much of this page is adapted from [thoughtbot's code review guide](https://github.com/thoughtbot/guides/blob/main/code-review/README.md).
* [The Art of Code Review: A Dropbox Story](https://www.objc.io/issues/22-scale/dropbox/) walks through the review process on the Dropbox iOS team.

Thanks to [@marionzualo](https://gist.github.com/marionzualo/82fbf4e3d20ef253d3ef) for compiling the original list.
