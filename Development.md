Development Process
-------------------

Branch master should always be production-ready.

http://scottchacon.com/2011/08/31/github-flow.html

Start work:

  * git clone <URL>
  * git checkout -b FEATURE
  * make changes, test until code in feature is ready for release

Tag the release candidate

  * git tag -a hpssic.VERSION.cN
  * make sdist
  * ../config/hpssic_test.py -R $HOME/prj/hpssic/dev -B $HOME/prj/hpssic/dev/dist -b FEATURE -r hpssic-VERSION.cN

If there are problems,

  * make changes, test until code is ready for release
  * go back to "Tag the release candidate"

If everything is good, we're ready to release

  * git checkout master
  * git merge FEATURE
  * edit hpssic/version.py
  * git commit -a (use release note for commit message)
  * git push
  * git tag -a hpssic.VERSION
  * git push --tag
  * ../config/hpssic_test.py -R git@github.com:ORNL-TechInt/hpss-crawler.git -B https://github.com/ORNL-TechInt/hpss-crawler/archive -r hpssic.VERSION

If everything is still good, we're ready to deploy

  * cd hpss-crawler01:/opt/hpssic/prod
  * pip install https://github.com/ORNL-TechInt/hpss-crawler/archive/hpssic-VERSION.tar.gz

Finally, clean up

  * delete any candidate tags leading up to the new release
  * delete the FEATURE branch to avoid future confusion
