## Update Version number in local files

1. Increment the version number in setup.py
2. Increment the version number in README.md

## Merge the branches in Git

Merge the developer branch to the Master Branch using Github

## Generate the new files for pip

Open Repo in Terminal 

`python setup.py sdist --format=gztar`

## Upload the data to sites

1. Use Github app to push the latest version to Github
2. Upload to PyPi via Terminal `$ twine upload dist/*`
    - If this causes issues, log into https://pypi.python.org/ and upload a new file manually.