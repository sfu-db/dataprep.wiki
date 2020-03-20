# Prerequisites

* Be a core team member (currently all the core members are from SFU-DB lab).
* A Github account that has the permission to release on this repo.
* The username and password to [PyPI](https://pypi.org/) for wheel uploading.
* [Just](https://github.com/casey/just) for command running.
* [python-semantic-release](https://github.com/relekang/python-semantic-release) for changelog generation.
* Others (by default you should already have: Linux, poetry, ...)

# Steps

* Keep your local workspace clean, ensure everything is already committed.
* Decide the release type: it should be any of `major`, `minor` or `patch`. Take a look at the standard for [rules](https://semver.org/).
* Run command `just release <release type>` and confirm.
* Go to the [release page](https://github.com/sfu-db/dataprep/releases) and edit the release note draft.
* Release the release note.
* Run `poetry publish`, fill in the username and password for publishing the library to PyPI.