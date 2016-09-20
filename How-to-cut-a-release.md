# How to cut the release

- npm run _prepublish
  - this will run the build, verify that the build has successfully finished before making the release

- commit with upgraded version in package.json. Message: Release: vx.x.x
- create tag on the previouse commit. Tag name: vx.x.x, message: Release vx.x.x
- push the commit together with the tag

- npm run _prepublish

- cd ./dist/src
- npm login
	- username: xxxxxx
	- email: xxxxxxxxx
	- password: xxxxxx
- npm publish