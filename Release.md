How to make a release.

1. Make sure your local repo is up to date
`git checkout master`

`git pull`
2. Create branch for tag
`git checkout -b release/v4.3.1`
3. Push naar origin
`git push origin release/v4.3.1`
4. Change the version number in the pom.xml files
`gedit pom.xml`

`gedit viewer/pom.xml`

`gedit viewer-admin/pom.xml`

`gedit viewer-commons/pom.xml`

`gedit viewer-config-persistence/pom.xml`

`gedit web-commons/pom.xml`

`git commit *pom.xml`

`git push` 

5. create tag
`git tag -f -a v4.3.1 `

`git checkout v4.3.1`

`git push origin v4.3.1`

6. Checkout master and change the version in the pom.xml with -SNAPSHOT (for example: 4.3.1-SNAPSHOT)
`gedit pom.xml`

`gedit viewer/pom.xml`

`gedit viewer-admin/pom.xml`

`gedit viewer-commons/pom.xml`

`gedit viewer-config-persistence/pom.xml`

`gedit web-commons/pom.xml`

`git commit *pom.xml`
7. Push master
`git push master`

8. build release
`git checkout release/v4.3.1`
`mvn install`

9. Go to github and make a release.

10. Add some change text. And publish the release.
