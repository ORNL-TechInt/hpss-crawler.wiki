Development Process
-------------------

Branch master should always be production-ready.

http://scottchacon.com/2011/08/31/github-flow.html

Get ready:

  * git clone <URL>
  * git checkout -b FEATURE

Start work:

  * make changes, test until code in feature is ready for release

Prepare a release candidate

  * edit hpssic/version.py and set version to VERSION.cN
  * commit all changes
  * git tag -a hpssic.VERSION.cN
  * make sdist
  * ../config/hpssic_test.py -R $HOME/prj/hpssic/dev -B $HOME/prj/hpssic/dev/dist -b FEATURE -r hpssic-VERSION.cN

If there are problems,

  * go back to "Start work"

If everything is good, we're ready to release

  * git checkout master
  * git merge FEATURE
  * edit hpssic/version.py
  * git commit -a (use release note for commit message)
  * git push
  * delete any candidate tags leading up to the new release
  * git tag -a hpssic.VERSION
  * git push --tag
  * ../config/hpssic_test.py -R git@github.com:ORNL-TechInt/hpss-crawler.git -B https://github.com/ORNL-TechInt/hpss-crawler/archive -r hpssic.VERSION

If everything is still good, we're ready to deploy, otherwise, back to "Start work"

  * cd hpss-crawler01:/opt/hpssic/prod
  * pip install https://github.com/ORNL-TechInt/hpss-crawler/archive/hpssic-VERSION.tar.gz

Finally, clean up

  * delete the FEATURE branch to avoid future confusion
