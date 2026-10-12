
## A1 (v1.0.0)
Throughout this project there was confusion regarding the workflow which led to mistakes being made at times, below is a list of them alongside steps we made to prevent them from happening again.
#### Commits on Main
This was during the initial setup phase, when importing the library and setting up the project, it was done on main instead of a separate branch. After checking in with the brief, we realized that it was better to do this through a PR, and we have not done a raw commit on main since.
#### Squashing Commits
Initially, our PRs into our `dev` branch were not squashed, this is as we were used to the workflow merging every commit made on a branch for history tracking. After confirming with the brief we switched to squashing every PR that was made.

In another case later down the line regarding [#67](https://github.com/IKIAT-Y/untitled-roulette-game/pull/67), a squash and merge was done through the command line locally (following GitHub's directions) but GitHub did not treat it as a proper merge, so it had to be merged again resulting in a duplicate commit. We have decided to not squash and merge locally after this.
#### PRs, Reviews and Comments
Initially, we did not use the code review function on GitHub and left generic comments for our code review, this was done for smaller features and we considered it okay, but as seen on [#38](https://github.com/IKIAT-Y/untitled-roulette-game/pull/38) a big PR was treated the same way. 
Issues were also not linked to the PRs themselves and the descriptions didn't mention any connected issues either.
After discussion with team members we laid down some more strict rules regarding PRs:
- PRs should always mention a connected issue.
- PRs should have a description of what was changed, the level of detail is up to the writer but it should at least cover everything that was implemented.
- A review should be requested by either the person opening the PR, or a reviewer volunteering to review the PR themselves. They then should read through the changes and suggest comments if applicable.
- After the review, either the reviewer or the original PR opener will **squash** and merge the branch.

## A2 (v2.0.0)
### Cloning and managing issues
**What happened:** Our group (Group 4) managed and created relevant issues directly in the central repository, but this was not the workflow that was intended for A2. Instead, we were supposed to clone issues from the central repository and manage issues we worked on within our organisation's fork, as A2's workflow was structured in a way to follow established practices when contributing to another team's project.

**Why:** We were having problems with GitHub's cloning issue feature. Because the previous group left us with numerous issues to work on, copying these all manually would have taken considerable time. Furthermore, completing all issues created by the previous group was not a marking criteria for A2. For this project, our lecturer confirmed that managing and creating issues directly inside the central repository was an acceptable workaround.

**Impact:** Other than the time lost to understand the structure and purpose of the intended workflow, the impact of this problem was minimal since our lecturer confirmed it was acceptable for our team to follow our previous workflow for issues. However, we are aware that this differs from the standard established practices, where external contributors generally do not have the permissions to create or edit issues directly in another organisation's repository.

**Corrective actions:**
- Continue to manage issues within the central repository as agreed with our lecturer, linking the issues to our relevant pull requests.
- Remember that our accepted approach is different from the standard OSS practices and understand why this difference exists (lack of permissions).

---

### 24th September 2026 - 28th September 2026: Editing the central repository wiki
**What happened:** Changes to the wiki were made directly to the central repository version instead of a copy on our group's (Group 4) organisation fork.

**Why:** Assumptions were made about the workflow expectations for A2. At the start, there was no explicit mention of workflow changes in the brief, so we assumed that both A1 and A2 followed a similar workflow structure. However, it was clarified later that this was not the case.

**Impact:** Other than a little time lost to adjust to the new wiki workflow, there was minimal impact.

**Corrective actions:**
-   Ensure that any future wiki changes are made to our group's fork, rather than editing the central repository's wiki.

---

### 22nd September 2026 - 5th October 2026: Used individual forks to contribute instead of one organisation fork
**What happened:** When contributing to our assigned project for A2, our group did not follow the intended A2 workflow, as we used individual forks, similar to A1, rather than sharing one fork under our group's organisation.

**Why:** At the beginning of the project assignment, there was no explicit mention of the workflow changes from A1 to A2, so our team assumed that both workflows were similar. While the assignment brief was later updated to include the workflow expectations, we should not have relied on these assumptions. Instead, we should have clarified these differences early on to ensure we fully understood the expected A2 workflow.

**Impact:** Moderately significant. This is because we had to pause our development progress to take the time to understand the new workflow and make sure that everyone in the team was on the same page before continuing.

**Corrective actions:**
- Ensure that any future contributions are made via the shared organisation fork, following the intended A2 workflow.
- Before continuing with development, ensure that all team members understand and adjust properly to the new workflow.

---

### 28th September 2026: `dev` branch in main repository failed to compile
**What happened:** While reviewing charm pull requests [#156](https://github.com/310-Team6-roulette/untitled-roulette-game/pull/156) and [#161](https://github.com/310-Team6-roulette/untitled-roulette-game/pull/161) separately, there seemed to be no issues with code compilation or implementation behaviour. However, both pull requests used different approaches to importing the charms in `CharmPool`: one used a generic `*`, while the other used individual imports. Since the individual imports was missing the charm introduced by the other pull request, it caused a compilation error after they were both merged to the `dev` branch.

**Why:** While the standard workflow was followed, this problem was primarily caused by delays in reviewing pull requests. As many pull requests began to accumulate, it became far more difficult to verify how their changes would interact when they merged together.

**Impact:** The impact was minimal as the compilation error was identified quickly and immediately fixed with issue [#168](https://github.com/310-Team6-roulette/untitled-roulette-game/issues/168).

**Corrective actions:**
- Increase the priority in reviewing pull requests, rather than just developing code
- Notify team members in the main communication channel whenever a pull request is uploaded

---

### 8th & 13th October 2026: Feature branch commit messages was formatted incorrectly 
**What happened:** When writing commit messages for [#177](https://github.com/310-Team6-roulette/untitled-roulette-game/pull/177) and [#187](https://github.com/310-Team6-roulette/untitled-roulette-game/pull/187) the standard commit messages structure was not followed. 

**Why:** There was a brief gap in work due to workflow changes, which caused the team member to forget standard workflow practices. 

**Impact:** The impact was negligible, only a slight deviation in protocol that was quickly fixed. Future commit messages followed standard conventions set in [CONTRIBUTING.md](https://github.com/SOFTENG-310-Group-4/untitled-roulette-game/blob/dev/CONTRIBUTING.md).

**Corrective actions:**
- Reminded team members of the correct workflow practices when writing commit messages.
- Reiterated commit naming conventions in private channels.