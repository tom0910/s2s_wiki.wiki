### If you've configured Git globally to use core.autocrlf input and you're still not seeing changes in line endings reflected in git diff, here are a few steps to troubleshoot:

Verify Configuration: Double-check your Git configuration to ensure core.autocrlf is set to input. You can view your Git configuration with:

`git config --global --get core.autocrlf`

It should output input.

### Force Refresh: Sometimes, Git's internal cache may need to be refreshed
 to reflect the new configuration. Try resetting the Git index (--force option might be needed):

`git rm --cached -r .`
`git reset --hard`

Set PAT on git:
``git remote set-url origin https://<your-PAT>@github.com/username/repository.git``

