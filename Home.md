# SQUIRREL - PG Subgroup Crawler

Welcome to the Wiki of our Subgroup. Here you should find all information about our project :)

## Project members

- [**Philipp Heinisch**](https://philippheinisch.de)
  - project leader is away :\
- Varun ​Eranki
  - E-Mail: varun.maitreya@gmail.com
  - Tel: 17640436402
  - in Slack
- Waleed ​ ​Bin ​ ​Arshad
  - E-Mail: waleedshah10@gmail.com
  - Tel: 015753243923
  - in Slack
- Meher Vivek Dheram
  - E-Mail: vivekdheram@gmail.com
  - Tel: +49 176 35766097
  - in Slack
- Philip ​ Frerk
  - in Slack
- Matthias​ ​Dürksen
  - in Slack
- Abhishek hassan Chandrashekar
  - E-Mail: abhishekhc1993@gmail.com
  - in Slack
- Ajay Subramanya Kudli Prasanna Kumar
  - E-Mail: ajay@campus.uni-paderborn.de
  - in Slack
- _Michael ​ ​Röder_ (Mentor)
  - Tel: ???
  - not in Slack

## Important links

1. [Google Drive](https://drive.google.com/open?id=0B1DPeuQ_uqmsU1JyTVBCSmN4b0U)
  - [Prerequirements](https://goo.gl/yAorQC)
1. [Kanboard](https://kanboard.cs.uni-paderborn.de/login)
  - Click on the login with the gitlab account whenever you login.
1. [Slack](https://247factchecking.slack.com/messages/C7G7E0Y0N/)
1. [Taiga](https://tree.taiga.io/project/philipf-pg/)
1. GIT
  - [Michael's Repository](https://github.com/dice-group/Squirrel)
  - [our Repository](https://github.com/varunmaitreya/Squirrel)
  - external Repositories from us
    - [Rep. to the Squirrel-Webservice](https://github.com/phhei/Squirrel-Webservice)
    - [Rep. to the SquirrelWebObject](https://github.com/phhei/SquirrelWebObject)
    - [Rep. to the Squirrel Vocabulary](https://github.com/varunmaitreya/squirrelontology.github.io.git)
    - [Rep. to the Redirection service of Squirrel Vocabulary](https://github.com/varunmaitreya/w3id.org.git)
    - [Rep. to the CKAN Crawler](https://github.com/varunmaitreya/CKANCrawler.git)

### How to GIT-it?

Assume, you have your current feature branch `F` (that was forked from the main branch `A` [long ago]) and the main branch `A` and you want to push your changes from the feature branch into the main branch `A`:

1. In IntelliJ, switch your workspace/ checkout to `F`
1. `Commit Directory` incl. *PUSH* in `F`
1. pull `A` into `F` and resolve * MERGE*-conflicts, but **ATTENTION**: there is a bug in IntelliJ 2017.3.5: if you check the checkbox _No commit_, it commits, if you leave it unchecked, it doesn't commit
1. check, wheater all is still compiling/ working
1. `Commit Directory` incl. *PUSH* in `F`
1. In IntelliJ, switch your workspace/ checkout to `A`
1. pull `F` into `A`
1. `Commit Directory` incl. *PUSH* in `A`

![looks like this in IntelliJ](http://www.philippheinisch.de/img/PG/git_pull.jpg)