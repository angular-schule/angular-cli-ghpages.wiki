## Where can I see my deployed url? _(specific to github pages only)_

Go to you repository settings, scroll down to the `GitHub Pages` section:

![Screenshot](images/ghpages_url.png)


## My CNAME file is deleted on every publish?! _(specific to github pages only)_

That's by design, the command overrides everything.
If it wouldn't do that, all the hashed bundles would stay, too!

You have to put a `CNAME` file into your `dist` folder.

Example:
```bash
ng build
echo "my-domain.com" > dist/CNAME
angular-cli-ghpages [OPTIONS]
```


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