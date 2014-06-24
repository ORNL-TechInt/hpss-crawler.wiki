Development Process
-------------------

master should always be production-ready.

Basic daily work cycle: off devel

 00. - git checkout devel
 01. - git checkout -b feature
 02. - make changes
 03. - test, generate distro, test distro
 04. - once feature is ready, merge to devel

Ready to do a release

 10. - git checkout devel
 11. - git checkout -b release
 12. - make changes
 13. - test, practice distributing, test distribution, update
      documentation, committing to branch release
 14. - once release is ready,
      14.1 merge to devel 
      14.2 merge to master
      14.3 git tag -a <version>
      14.4 generate official distro from master
      14.5 deploy
      14.6 git branch -d release

Production has bug, need hotfix

 20 - git checkout master
 21 - git checkout -b hotfix
 22 - make changes
 23 - test, distribute, test distro, committing to branch hotfix
 24 - once hotfix is ready
      24.1 - merge to devel
      24.2 - merge to master
      24.3 - git tag -a <version>pN
      24.4 - generate patched distro from master
      24.5 - deploy
      24.6 - git branch -d hotfix