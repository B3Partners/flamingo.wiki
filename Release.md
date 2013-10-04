How to make a release.

* Make sure your local repo is up to date
`git checkout master`

`git pull`
* Create branch for tag
`git checkout -b release/v4.3.1`
* Push naar origin
`git push origin release/v4.3.1`
* Change the version number in the pom.xml files
`gedit pom.xml`

`gedit viewer/pom.xml`

`gedit viewer-admin/pom.xml`

`gedit viewer-commons/pom.xml`

`gedit viewer-config-persistence/pom.xml`

`gedit web-commons/pom.xml`

`git commit *pom.xml`

`git push` 

* create tag
`git tag -f -a v4.3.1 `

`git checkout v4.3.1`

`git push origin v4.3.1`

* Checkout master and change the version in the pom.xml with -SNAPSHOT (for example: 4.3.1-SNAPSHOT)
`gedit pom.xml`

`gedit viewer/pom.xml`

`gedit viewer-admin/pom.xml`

`gedit viewer-commons/pom.xml`

`gedit viewer-config-persistence/pom.xml`

`gedit web-commons/pom.xml`

`git commit *pom.xml`
* Push master
`git push master`

* build release
`git checkout release/v4.3.1`
`mvn install`

* Go to github and make a release.

* Rename the builded war's (remove the version number) and drop them in the upload box.

* Add some change text. And publish the release.

