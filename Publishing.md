## Feature Workflow

1. `git clone git@github.com:versionone/vue.git VersionOne-UI && cd VersionOne-UI`
1. Create your changes on a feature branch. Once ready, submit a pull request to the `master` branch.
	- if adding new SVG icons, ensure you have committed the built Icons (built from the command `./gulp 
	build/icons`) to your feature branch
1. Once your PR has been merged, you are ready to publish from `master`

## Publishing Workflow

1. Ensure you are logged in to NPM CLI with the appropriate account via `npm adduser`.
1. `git checkout master`
1. `./gulp publish {version}` where `{version}` is one of the following: patch, minor, major, or next.
	- for more information on patch, minor, and major, see the [semantic version docs](http://semver.org/)
	- `next` is primarily used for experimental or currently in flight VersionOne UI features to be used within 
	LifeCycle or Continuum
	
**Note**: for major/minor versions, the docs site will automatically be deployed to [http://github
.io/versionone/vue/release](http://github.com/versionone/vue/release).