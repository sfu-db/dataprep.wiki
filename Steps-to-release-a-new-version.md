# Prerequisites

* Be a core team member (currently all the core members are from SFU-DB lab).
* A Github account that has the permission to do a release on this repo.
* The username and password to [PyPI](https://pypi.org/) for wheel uploading.
* [Semantic release](https://github.com/relekang/python-semantic-release).
* The [Github command-line tool](https://github.com/github/hub).
* [Development tools](Prerequisites-for-development)

# Steps
- [ ] Install [gh](https://github.com/cli/cli)
- [ ] Keep your local workspace clean, ensure everything is already committed / pulled. Note: the release starts from the local develop branch.
- [ ] Decide the release type: it should be any of `major`, `minor` or `patch`. Take a look at the standard for [rules](https://semver.org/).
- [ ] Run command `just release-note` to check the release note.
- [ ] Run command `just release <release type>` and confirm.
- [ ] Go to the [release page](https://github.com/sfu-db/dataprep/releases) and edit the release note draft.
- [ ] Publish the release note.
- [ ] Run `poetry publish`, fill in the username and password for publishing the library to PyPI.
- [ ] Update the conda recipe (Talk to @dovahcrow if you are first time doing it).
