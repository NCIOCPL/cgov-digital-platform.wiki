# Here is a high-level overview of our git process
1. **All development should be done against a fork of the repo** See [Working with your Fork](Working-with-your-Fork) below. 
1. We will follow the [git-flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) pattern. Branches within this repository can be:
   * `master` is only used to hold released software (*there can be only one*)
   * Story development is done against the `develop` branch (*there can be only one*)
   * A `release/vX.Y.Z` branch will be created from develop when dev is complete and QA starts in preparation of a release 
      * Bug fixes found in the release code will be applied to that release branch
      * Stories for the next releases can be targeted against the `develop` branch during this phase
   * [**FUTURE**]`feature/short-name` branches can be created for more complex work that may encompass multiple tickets, and be worked on by multiple developers. For example implementing a new complex modules (e.g. an app module like Clinical Trials Search) can be done here and merged into develop when complete.
     * This will not be used for the first few sprints of the initial implementation.
   * [**FUTURE**] `hotfix/short-name` or `hotfix/num-short-name` branches are created from master and are for emergency hot fixes
     * Obviously this is not going to be used for the initial implementation
1. Developers will create `ticket/num-short-name` branches (**in their fork**) to implement their tickets
      * This branch should be based off of a **current** `develop`, `release/vX.Y.Z` or `feature/short-name` branch in their fork
      * **One feature or fix, i.e. a GitHub Issue (ticket), per branch please**
      * If your feature requires you to pull in another fix ticket, it can be added into that feature branch instead of creating a new fix branch. Although, please minimize this.
1. When the developer is done, they will submit a pull request to merge the changes into the `develop`, `release/vX.Y.Z` or `feature/short-name` branch of the NCIOCPL/cgov-digital-platform repository
   * These Pull Requests should use the "[Squash and merge](https://help.github.com/articles/about-pull-request-merges/#squash-and-merge-your-pull-request-commits)" 
     * This ensures a *single* commit is applied to the NCIOCPL repository
       * The title for the commit should reflect the work in the main ticket and include the pull request number.
         * For example "Implemented the Chicken Module (#92)"
       * The commit message should be cleaned up with the salient details. e.g:
         * Resolves #33
         * Fixed #10
         * Updated Documentation on the dangers of Crab Harvesting
      * This is in lieu of the commits that may happen during development, e.g:
        * Initial Chicken Module 
        * Resolves #33
        * Fixed Chicken Module info file to require Wood and Chicken Wire modules
        * Fixed a bug in setting up the Coop
        * Fixed #10
        * Updated Readme.md
        * Some other Chicken Issue
        * Updated Readme.md
4. The `release->master`, `hotfix->master`, `feature->develop` pull requests should use the normal "Merge pull request" option. This will keep each of the individual commits that represent a ticket so that, if needed, that commit could be reverted, undoing the ticket.   

# Working with your Fork
## Setting it up
1. Fork through the GitHub interface
2. Clone your fork locally
3. Set the upstream remote:
   * Run `git remote add upstream https://github.com/nciocpl/cgov-digital-platform.git` to let the local repo know about the original source. (This will allow you to refresh your local develop from the original source)
   * Run `git remote set-url --push upstream DISABLE` to protect you from accidentally pushing anything to the nciocpl repo
