How to make a release.

* Make sure your local repo is up to date
`git checkout master`

`git pull --rebase`
* Create branch for tag
`git checkout -b release/v4.3.1`
* Push naar origin
`git push origin release/v4.3.1`
* Change the version number in the pom.xml files (update the number and remove 'snapshot')

`gedit pom.xml */pom.xml`

`git commit *pom.xml`

`git push` 

* create tag
`git tag -f -a v4.3.1 `

`git checkout v4.3.1`
(negeer de melding over 'detached head state', je kan hier niks committen)

`git push origin v4.3.1`

* Checkout master and change the version in the pom.xml with -SNAPSHOT (for example: 4.3.1-SNAPSHOT)

`git checkout master`

`gedit pom.xml */pom.xml`

`git commit *pom.xml`
* Push master
`git push`

* build release
`git checkout release/v4.3.1`
`mvn clean install`

* Go to github, klik on the releases link. At the top there is a non release tag. Edit the Tag and add some text

* Rename the builded war's (remove the version number) and drop them in the upload box.

* Publish the release.

* Mail the mailing list

* Close the milestone