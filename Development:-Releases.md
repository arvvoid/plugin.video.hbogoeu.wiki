The add-on code is both Python 2 and 3 compatible and both Kodi 18 and 19 compatible, and it will stay that way at least until Kodi 19 Matrix Stable is out and mature.

The master branch contains code ready for the current stable Kodi 18.x version as it is. 
An automated script will make releases for both Kodi 18 Leia and Kodi 19 Matrix from the same source (the difference is only in the xbmc.python version in addon.xml).

## Instructions/memo for repository maintainer:

These commands work from UNIX like systems (UNIX,LINUX,macOS, linux like enviroments on other os,ecc...):

From local to make ZIPs for both leia and matrix simply run:
`make`

To just run test (default: leia if you are on a branch called matrix, matrix tests will be run):
`make test`

To run tests for both leia and matrix on same code run:
`make test-multi`

Make ZIPs skip tests:
`make zip`

Make ZIP from the last commit on the current branch:
`make git-zip`

Edit ABI for leia:
`make abi-leia`

Edit ABI for matrix:
`make abi-matrix`

### To create a release and publish to the official Kodi add-on repository 

simply create a new tag starting with v. and push the tag, example:

`git tag v.2.5.5`
`git push --tags`

Git actions on this repository will take care of all the rest