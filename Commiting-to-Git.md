# Branching Model & Workflow details

- `Main Branch:` As the name says, the main branch, which is to be stable, tested version
- `Feature Branches:` For ongoing development, connected sets of changes, merged back into main once done
- `Hotfix Branches:` Used for critical bug fixes on main, undergo review before merging back

# Making Good Commits
- Try to make smaller, but more frequent commits throughout the day, as it's easier to fix and review
- Add a descriptive message of `what kind of changes were made`, and `why they were neccessary`
- Use prefixes in commit messages

  - `When ADDING a new function`

    ```
    ADD: < what has been added >
    ```

  - `When FIXING an error`

    ```
    FIX: Bug < [what bug] > [description]
    ```

  - `When REMOVING code, files`

    ```
    DEL: < what has been removed >
    ```

  - `When UPDATING something`

    ```
    UPD: < what has been updated >
    ```
- Committing not fully-functional additions is possible if `all tests pass` and nothing breaks because of it.
- Every commit should be logically connected to one another, if it contains the word `and`, split it into multiple commits
-  Use `git rebase` to have linear history
- Use the `git add -p` command to prepare and verify the contents of the commit before finalizing it
  - `git diff --cached` to review
- Avoid `force push` unless really neccessary


- `Some tips about writing helpful commit messages:`
  - Separate the title from the body with a blank line
  - Subject line <= `50 characters` + [imperative mood](https://en.wikipedia.org/wiki/Imperative_mood)
  - Use the body to explain what and why vs. how.
  - Body <= `72 characters` + `why` and `how`


## Helpful Resources

- [Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
- [A Successful Git Branching Model](http://nvie.com/posts/a-successful-git-branching-model/)
- [Git-Flow Cheatsheet](http://danielkummer.github.io/git-flow-cheatsheet/)
- [Using Git-Flow to Automate Your Git Branching Workflow](http://jeffkreeftmeijer.com/2010/why-arent-you-using-git-flow/)
