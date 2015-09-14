Development Process
-------------------

master should always be production-ready.


Start work:

  * git clone <URL>
  * git checkout -b FEATURE
  * make changes, test until code in feature is ready for release

Tag the release candidate

  * git tag -a <version>.cN
  * fetch from 'releases'
  * test

If there are problems,

  * make changes, test until code is ready for release
  * go back to "Tag the release candidate"

If everything is good, we're ready to release

  * git checkout master
  * git merge FEATURE
  * git tag -a hpssic-VERSION
  * fetch from releases
  * test

If everything is still good, we're ready to deploy

  * cd hpss-crawler01:/opt/hpssic/prod
  * pip install https://github.com/ORNL-TechInt/hpss-crawler/archive/hpssic-VERSION.tar.gz
