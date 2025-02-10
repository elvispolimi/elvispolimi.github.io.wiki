The website is static, we use [hugo] to build the website starting from a markdown representation.

## Repository structure

All the website pages are stored in the `content` folder as markdown files. The main configuration file that defines the menu is `hugo.toml`, stored in the repository root folder. These are the only file that defines the website content.

## How to contribute

1. Clone the repository locally.
1. Create a new dedicated branch, e.g. `$ git switch -c add/paper`
1. Add content
1. Try locally the website using hugo, i.e. `$ hugo server` in the repository root
1. Once satisfied with the content, push the changes
1. Create and resolve a pull request. Github actions will compile and deploy the new website automatically
1. Perform cleanup operations
  1. `$ git switch main`
  1. `$ git pull origin main`
  1. `$ git push origin --delete add/paper` if you didn't already delete it in the merge request, otherwise `$ git remote prune origin`
  1. `$ git branch --delete add/paper`

**NOTE**: you can use spack to install hugo locally, e.g. `$ spack install hugo@0.140.2+extended`

