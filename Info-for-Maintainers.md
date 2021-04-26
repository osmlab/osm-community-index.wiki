This page contains useful information for maintainers, including how to clone and build the project.

You don't need to know all of this if you just want to contribute to the index!

- [Prerequisites](#prerequisites)
- [Project Setup](#project-setup)
- [Building the index](#building-the-index)
- [Releasing](#releasing)
- [Other commands](#other-commands)


&nbsp;

## Prerequisites

- [Node.js](https://nodejs.org/) version 10 or newer
- [`git`](https://www.atlassian.com/git/tutorials/install-git/) for your platform


&nbsp;

## Project Setup

#### Installing

- Clone this project, for example:
  `git clone git@github.com:osmlab/osm-community-index.git`
- `cd` into the project folder,
- Run `npm install` to install libraries

#### Updates

- `git pull origin --rebase` is a good way to keep your local copy of the code updated
- rerun `npm install` whenever dependencies are updated in `package.json`


&nbsp;

## Building the index

- `npm run build`
  - Takes a few seconds and should be run whenever the `resources/*` or `features/*` files change
  - Processes custom locations under `features/**/*.geojson` into `dist/featureCollection.json`
  - Make sure to check in code when done, with something like `git add . && git commit -m 'npm run build'`


&nbsp;

## Releasing

- `npm run dist`
  - Takes a few seconds and generates all the files in `dist/*`
  - The semantic version number of the project is updated automatically:
  `major.minor.patch` where patch is the date in `yyyymmdd` format
  - Make sure to check in code when done, with something like `git add . && git commit -m 'npm run dist'`
  - Projects which pull osm-community-index data from GitHub (such as <https://openstreetmap.community>) will appear updated soon after `npm run dist`
  - Other downstream projects may pull from `dist/*` too

To publish an official release, follow the steps in the [Release Checklist](Release-Checklist).
  - Official releases are stable forever and available via NPM or on CDNs like JSDelivr
  - Projects which pull osm-community-index from NPM or a CDN (such as RapiD) will appear updated soon after publishing
  - Publishing the code to NPM requires rights to run `npm publish`


&nbsp;

## Other commands

- `npm run lint` - Checks the JavaScript code for correctness
- `npm run test` - Runs tests agains the Javascript code
- `npm run` - Lists other available commands

