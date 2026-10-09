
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

## A2
### 28th September 2026: `dev` branch in main repository failed to compile
**What happened:** While reviewing charm pull requests [#156](https://github.com/310-Team6-roulette/untitled-roulette-game/pull/156) and [#161](https://github.com/310-Team6-roulette/untitled-roulette-game/pull/161) separately, there seemed to be no issues with code compilation or implementation behaviour. However, both pull requests used different approaches to importing the charms in `CharmPool`: one used a generic `*`, while the other used individual imports. Since the individual imports was missing the charm introduced by the other pull request, it caused a compilation error after they were both merged to the `dev` branch.

**Why:** While the standard workflow was followed, this problem was primarily caused by delays in reviewing pull requests. As many pull requests began to accumulate, it became far more difficult to verify how their changes would interact when they merged together.

**Impact:** The impact was minimal as the compilation error was identified quickly and immediately fixed with issue [#168](https://github.com/310-Team6-roulette/untitled-roulette-game/issues/168).

**Corrective actions:**
- Increase the priority in reviewing pull requests, rather than just developing code
- Notify team members in the main communication channel whenever a pull request is uploaded

### 8th October 2026: Feature branch commit messages was formatted incorrectly 
**What happened:** When writing commit messages for [#177](https://github.com/310-Team6-roulette/untitled-roulette-game/pull/177) the standard commit messages strucutre was not followed. 

**Why:** There was a brief gap in work due to workflow changes, which caused the team member to forget standard workflow practices. 

**Impact:** The impact was negligible, only a slight deviation in protocol that was quickly fixed. 

**Corrective actions:**
- Reminded team members of the correct workflow practices when writing commit messages
