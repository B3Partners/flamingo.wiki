How to make a release.

1. Make sure your local repo is up to date
`git checkout master`
`git pull`
2. Create branch for tag
`git checkout -b release/v4.3.1`
3. Push naar origin
`git push origin release/v4.3.1`
4. Change the version number in the main pom.xml
`gedit pom.xml`
`git commit pom.xml`
`git push` 
5. create tag
`git tag -f v4.3.1`
`git checkout v4.3.1`
`git push origin v4.3.1`
6. Change the version number in the main pom.xml
