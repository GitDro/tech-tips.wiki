[Python venv source](https://medium.com/wealthy-bytes/the-easiest-way-to-use-a-python-virtual-environment-with-git-401e07c39cde)

Within project directory run:

`python3 -m venv my-env-name` or could always make it [hidden](https://code.visualstudio.com/docs/python/environments_ with:

`python3 -m venv .my-venv-name`

To start virtual env, run:

`source my-env-name/bin/activate` which integrates nicely with vscode, run `deactivate` to stop.

While working with git:

* ignore env from source control `echo 'my-env-name' > .gitignore`
* instead save requirements with `pip3 freeze > requirements.txt`

