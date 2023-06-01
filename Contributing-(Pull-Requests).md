Before submitting a pull request, please ensure the following:

1. Use descriptive, terse pull request titles.

2. If one doesn't exist, create an issue with a basic description for each pull requested branch. Branches should be titled in the format #ofISSUE-DESC. 

2. Keep branch names descriptive, but shorten the titles as much as possible to prevent issues with Git CLI. It and others can be set to display the active branch name. Super long names make it difficult to work on the CLI.  
Bad branch name: `long-night-session-fixing-issues-discovered-on-friday-second-attempt`  
Poor branch name: `262-create-migration-to-populate-the-new-selected_aid-field-on-existing-installations`  
Better branch name: `262-migration-to-populate-selected-aid-field`

3. Only one branch per issue on GitHub - remove related branches that were generated during the dev process. You can keep a local copy if you wish, but make it easy on the pull request reviewer by not keeping `#123-update-date`, `#123-update-date-copy`, `#123-update-date-3rd-try`. The reviewer cleans up the final branch, and if there is more than one for the issue, they are left to do more clean-up best done by original branch author.

4. Clean-up a branch before commiting - not doing so slows down the review process tremendously. Especially important:

- No changes to files unrelated to the issue should be included.
- Formatting issues, especially indentation problems, require the reviewer to do fix-ups before even starting to review the code.
- Expand on your variables. The pull request should not include variables like `$newVariable`.


