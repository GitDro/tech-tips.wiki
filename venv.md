Within project directory run:

`python3 -m venv my-env-name`

To start virtual env, run:

`source my-env-name/bin/activate` which integrates nicely with vscode, run `deactivate` to stop.

While working with git:

* ignore env from source control `echo 'my-env-name' > .gitignore`
* instead save requirements with `pip3 freeze > requirements.txt`

