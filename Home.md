Welcome to the coders-website-2025 wiki!

## How to publish changes to website

In order to publish changes to <https://unsw-coders.netlify.app> you need to follow three steps.

### git

Get the latest version of the code. In the local computer first check that the code is up to date:

```
git checkout main
git fetch
git status
```

Follow up with other `git` commands if you need to pull, merge or resolve any conflicts. 

If you get the message `nothing to commit, working tree clean`, you are ready for the next step. 

### quarto render

Test that the quarto project renders fine with:

```
quarto render
quarto preview
```

If something needs fixing, **create a new branch**, do not work directly on the main branch. 

### quarto publish

The project should have a valid `_publish.yml` file with the url and id for the deployment. 

Using quarto you can do:

```
quarto publish
```

And select `Publish update to: › https://unsw-coders.netlify.app (Netlify - coders@unsw.edu.au)`.

Check the shared documents of the Core Committee for information about the login credentials for the email, GitHub and Netlify.

