This repo is configured to allow us to **deploy the demo site** to GitHub pages and **publish the theme** to NPM. It's good practice to do this anytime we're ready to release a updates to the Polaroid theme. 

_You can learn more about how I set it up from this [Gatsby Theme development guide](https://hackernoon.com/creating-new-gatsby-theme-with-typescript-mdx-and-theme-ui-tz1c3u3u) I wrote._

# Prepare for Release
1. Verify that your changes are working on a production build of your demo site
```shell
yarn workspace demo build
```
```shell
yarn workspace demo serve
```
2. If everything is working, update the theme's version in the `/theme/package.json` file. This repo uses [semantic versioning](https://www.gatsbyjs.org/docs/themes/conventions/?ref=hackernoon.com#breaking-changes).
3. Commit your latest changes (to the `master` branch)

# Deploy Demo Site to GitHub Pages
Typically, the deploy script will deploy whatever is on the `master` branch for the demo site.

1. Change directory to the demo site
```shell
cd demo
```

2. Run the deploy command
```shell
yarn deploy
```
_:warning: **Note:** You should **avoid** combining steps #1 and #2 by doing `yarn workspace demo deploy`, because there is currently a bug where Gatsbly does not correctly prefix the paths._

3. Review the changes on GitHub pages (https://shetharp.github.io/gatsby-theme-polaroid/)

# Publish Theme as a Package to NPM
1. Verify that you are logged into npm by running
```shell
npm whoami
```
2. Change directories into your theme workspace
```shell
cd theme
```
3. Publish to npm!
```shell
npm publish --access-public
```
