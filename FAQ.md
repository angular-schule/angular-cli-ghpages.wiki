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


## Why is the routing not working correctly on hard reload?! _(specific to github pages only)_

That's because you are missing a 404 page.
The old `github-pages:deploy` command created a `404.html` file in the `dist` folder.
This was required to fully support the router [`PathLocationStrategy`](https://angular.io/docs/ts/latest/api/common/index/PathLocationStrategy-class.html).
Right now you have to copy `index.html` to `404.html` on your own.
Please submit an [issue](https://github.com/angular-buch/angular-cli-ghpages/issues) if you really want this feature back.

Example:
```bash
ng build
cp dist/index.html dist/404.html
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