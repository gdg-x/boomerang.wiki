Prerequisites

1. Node.js needs to be installed - [Download](https://nodejs.org/en/download/stable)

Instructions

1. Fork the [project](https://github.com/gdg-x/boomerang)
1. Clone the project locally using the address of your fork - [Instructions](https://help.github.com/articles/creating-project-pages-manually/#make-a-fresh-clone)
1. `cd boomerang`
1. Change to the `gh-pages` branch - `git checkout --orphan gh-pages origin/gh-pages`
1. Edit `app/services/configService.js` with an IDE or text editor
1. Customize the fields - [Instructions](https://github.com/gdg-x/boomerang#configuration)
1. From the boomerang directory on the CLI do `npm install`
1. Build the scripts - `npm runScript buildProd`
1. Commit your changes - `git commit -a -m "Enable site"`
1. Push your changes to GitHub - `git push origin gh-pages`
1. Visit `http://<username>.github.io/boomerang/`
1. Rejoice!

Updating your site to the latest Boomerang

1. `git remote add upstream git@github.com:gdg-x/boomerang.git`
1. `git fetch upstream`
1. `git merge upstream/gh-pages gh-pages`
1. `git push origin/gh-pages`

Additional Configuration

1. Setup a custom domain to point to your new site
  - TBA