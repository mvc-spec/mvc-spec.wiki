# Releasing

## Prepare

Before doing a release, you should run this to verify your setup and that the build works correctly:

    mvn -Prelease -Dgpg.executable=gpg2 clean install

## Release

Set a few environment variables for the release:

    export RELEASE_VERSION="1.0.0-RC1"
    export DEVELOP_VERSION="1.0.0-SNAPSHOT"

Create local release branch: 

    git checkout master
    git fetch --all
    git merge upstream/master
    git checkout -b release

Update the version:

    mvn versions:set versions:commit -DprocessAllModules=true -DnewVersion=${RELEASE_VERSION}
    git commit -am "Updating version for ${RELEASE_VERSION} release"

Initialize the gpg agent so you won't get asked for the password during the build:

    echo "Foobar" | gpg2 --clear-sign

Do the release:

    mvn -Prelease -Dgpg.executable=gpg2 clean deploy

Log into Sonatype OSS, then "close" and "release" the staging repository.

If everything worked fine, tag the revision:

    git tag ${RELEASE_VERSION}

Update the version:

    mvn versions:set versions:commit -DprocessAllModules=true -DnewVersion=${DEVELOP_VERSION}
    git commit -am "Preparing for next development iteration"

Merge everything to master:

    $ git checkout master
    $ git merge release
    $ git branch -d release

Then push your changes:

    $ git push
    $ git push --tags

Your are done!