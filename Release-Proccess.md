# Release process
## Collection changes in trunk
One feature == one commit (Squash strategy)
* feature 1 
* feature 2

## Doing release
1. [GH] Create Pull request from trunk->master
2. [GH] Create Release Commit (pom.xml and README.md)
3. [GH] Merge PR with "Merge commit"
4. [Local] Pull commit to releaser's computer
5. [Local] Git tag vX.Y.Z
6. [Local] Git push tags
7. [GH] Make release in GH web-interface 
## Post release
1. [Local] go to trunk and backsync from master with merge commit

