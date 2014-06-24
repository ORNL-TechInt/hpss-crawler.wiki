Development Process
-------------------

master should always be production-ready.

Basic daily work cycle: off devel

 00. git checkout devel
 01. git checkout -b feature
 02. make changes
 03. test, generate distro, test distro
 04. once feature is ready, merge to devel

Start a release, once enough features are accumulated in devel

 10. git checkout devel
 11. git checkout -b release
 12. make changes to finalize the release: test, practice
     distributing, test distribution, update documentation, committing
     to branch release
 13. after each round of changes, 'git commit', 'git push'

Once release is ready in the 'release' branch

 14. merge to devel 
 14. merge to master
 14. git tag -a <version>
 14. generate official distro from master
 14. deploy
 14. git branch -d release

Production has bug, need hotfix

 20. git checkout master
 21. git checkout -b hotfix
 22. make changes
 23. test, distribute, test distro, committing to branch hotfix

Once the fix is ready in branch 'hotfix'

 24. merge to devel
 24. merge to master
 24. git tag -a <version>pN
 24. generate patched distro from master
 24. deploy
 24. git branch -d hotfix