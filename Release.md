How to make a release.

1. Make sure your local repo is up to date
`git checkout master`
`git pull`
2. Change the version number in the main pom.xml
3. Create Tag
`git tag -a v4.3.1`
4. Push tag 
`git checkout v4.3.1`
`git push origin v4.3.1`