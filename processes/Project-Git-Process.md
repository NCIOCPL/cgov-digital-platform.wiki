Here is a high-level overview of our git process:
1. Each feature or fix, i.e. a GitHub Issue (ticket), will have its own branch.
2. If your feature requires you to pull in another fix ticket it can be added into that feature branch instead of creating a new fix branch. Please minimize this.
3. Each Pull Request should be a "[Squash and merge](https://help.github.com/articles/about-pull-request-merges/#squash-and-merge-your-pull-request-commits)" into the Develop/Release Branch.
   * The commit message should be cleaned up with the salient details. e.g:
        * Implemented Chicken Module
        * Fixed issue #10
        * Updated Documentation on the dangers of Crab Harvesting
   * This is in lieu of the commits that may happen during development, e.g:
      * Initial Chicken Module
      * Fixed Chicken Module info file to require Wood and Chicken Wire modules
      * Fixed a bug in setting up the Coop
      * Fixed issue #10
      * Updated Readme.md
      * Some other Chicken Issue
      * Updated Readme.md
   * The title for the commit should reflect the main ticket and include the pull request number.
     * One could argue the PR has a good title, then there would be no need to update the PR commit.
4. When the Release branch is merged to master it should be a Normal Merge so that each of the pull requests the individual features and fixes are individual commits.