## I'm just getting an unspecified error.

If your message is always: `'Unspecified error (run without silent option for detail)'`,
then please refer to the [`--no-silent`](https://github.com/angular-schule/angular-cli-ghpages#no-silent) option.


## Where can I see my deployed url? _(specific to github pages only)_

Go to you repository settings, scroll down to the `GitHub Pages` section:

![Screenshot](images/ghpages_url.png)


## My CNAME file is deleted on every publish?! _(specific to github pages only)_

That's by design, the command overrides everything.
If it wouldn't do that, all the hashed bundles would stay, too!

Please check the `--cname` option which adds the file for you.

<!--
## How can I contribute to angular-cli-ghpages?

```bash
git clone https://github.com/angular-buch/angular-cli-ghpages.git
cd angular-cli-ghpages
npm link
```

`npm link` is very similar to `npm install -g` except that instead of downloading the package
from the NPM repo, the just cloned `angular-cli-ghpages/` folder becomes the global package.

Now you can use `ngh` via the command line.
Please read the official [npm-link documentation](https://www.npmjs.org/doc/cli/npm-link.html)
and the [npm-link cheatsheet](http://browsenpm.org/help#linkinganynpmpackagelocally) for more information.
-->

## How do I publish to a Root User or Organization Repository?

>"If your site is a User or Organization Page that has a repository named `<username>.github.io` or `<orgname>.github.io`, you cannot publish your site's source files from different locations. User and Organization Pages that have this type of repository name are only published from the `master` branch." - [GitHub](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/)

All this means is that you have to keep your published files in the `master` branch.

Create a new branch for your source files, `source` for example, and only work from within that branch.

When you're ready to publish your website specify the `master` branch by using `--branch=master`.

## I get the following error: `An unhandled exception occurred: Configuration 'test' is not set in the workspace.`


Starting with version 1 the option `--configuration` was renamed to `--build-target`.

BEFORE:
```
ng deploy --configuration=test
```

NOW:
```
ng deploy --build-target=test
```

## Why is it prompting multiple times for my SSH password/passphrase?

Don't worry, this is normal behavior on unix systems if you have a password on your ssh key. `angular-cli-ghpages` does multiple git operations, which can cause multiple SSH prompts. You can avoid these prompts by configuring an ssh agent.
```