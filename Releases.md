# Releases
This page will probably only be relevant for people of the Bootstrap team since it describes what steps will need to be taken for a new release.

## Versioning
For every version, a new GitHub project will be made to get an overview of all the changes. Every relevant PR should be added to board to get an overview of all changes.

## Creating a release
Releases can be created by members of the [Bootstrap team](https://github.com/orgs/twbs/people). RFS can be published on [npm](https://www.npmjs.com/package/rfs) by [@MartijnCuppens](https://github.com/MartijnCuppens) and [@XhmikosR](https://github.com/XhmikosR). When creating a release, the following steps are taken:
1. Create an overview of all the changes listed on the project board.
2. Create release branch
3. Run the appropriate [`npm version` command](https://docs.npmjs.com/cli/version) (differs for major/minor/patch)
4. Push branch to Github. Make sure the tag is also pushed.
4. Create PR
5. Review by people of Bootstrap team.
6. Merge PR
7. [Publish](https://docs.npmjs.com/cli/publish) on npm
8. Create a release on Github

Once a new PR is made after a release, create a new project to track

## Syncing with Bootstrap
Everytime the `scss.scss` file is changed, the changes will also need to be applied in Bootstrap.

## Release cycles
There are no release cycles for RFS because of the small size of this project but if there's a change to `scss.scss` which affects Bootstrap, the release should be on the day as the Bootstrap release.