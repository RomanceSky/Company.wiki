虚拟环境
```
$ brew install pyenv-virtualenv

eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"

pyenv install 3.6.5
$ pyenv virtualenv 3.6.5 cobraenv


$ pyenv version
3.4.3 (set by /home/yyuu/.pyenv/version)
$ pyenv virtualenv venv34irtualenv venv34
图片[图片](https://note.youdao.com/yws/res/32311/WEBRESOURCEd178bb11c18fc562f3fc4fad0410780f)
List existing virtualenvs
pyenv virtualenvs shows you the list of existing virtualenvs and conda environments.

$ pyenv shell venv34
$ pyenv virtualenvs
  miniconda3-3.9.1 (created from /home/yyuu/.pyenv/versions/miniconda3-3.9.1)
  miniconda3-3.9.1/envs/myenv (created from /home/yyuu/.pyenv/versions/miniconda3-3.9.1)
  2.7.10/envs/my-virtual-env-2.7.10 (created from /home/yyuu/.pyenv/versions/2.7.10)
  3.4.3/envs/venv34 (created from /home/yyuu/.pyenv/versions/3.4.3)
  my-virtual-env-2.7.10 (created from /home/yyuu/.pyenv/versions/2.7.10)
* venv34 (created from /home/yyuu/.pyenv/versions/3.4.3)
There are two entries for each virtualenv, and the shorter one is just a symlink.

Activate virtualenv
Some external tools (e.g. jedi) might require you to activate the virtualenv and conda environments.

If eval "$(pyenv virtualenv-init -)" is configured in your shell, pyenv-virtualenv will automatically activate/deactivate virtualenvs on entering/leaving directories which contain a .python-version file that contains the name of a valid virtual environment as shown in the output of pyenv virtualenvs (e.g., venv34 or 3.4.3/envs/venv34 in example above) . .python-version files are used by pyenv to denote local Python versions and can be created and deleted with the pyenv local command.

You can also activate and deactivate a pyenv virtualenv manually:

pyenv activate <name>
pyenv deactivate
Delete existing virtualenv
Removing the directories in $(pyenv root)/versions and $(pyenv root)/versions/{version}/envs will delete the virtualenv, or you can run:

pyenv uninstall my-virtual-env
virtualenv and venv
There is a venv module available for CPython 3.3 and newer. It provides an executable module venv which is the successor of virtualenv and distributed by default.

pyenv-virtualenv uses python -m venv if it is available and the virtualenv command is not available.
```
我的
```

charolimdeMacBook-Air:~ charolim$ pyenv virtualenv 3.6.5 cobraenv
pyenv-virtualenv: `3.6.5' is not installed in pyenv.
charolimdeMacBook-Air:~ charolim$ pyenv install 3.6.5
python-build: use openssl from homebrew
python-build: use readline from homebrew
Downloading Python-3.6.5.tar.xz...
-> https://www.python.org/ftp/python/3.6.5/Python-3.6.5.tar.xz
Installing Python-3.6.5...
python-build: use readline from homebrew
Installed Python-3.6.5 to /Users/charolim/.pyenv/versions/3.6.5

charolimdeMacBook-Air:~ charolim$ pyenv version
system (set by /Users/charolim/.pyenv/version)
charolimdeMacBook-Air:~ charolim$ pyenv virtualenv 3.6.5 cobraenv
Requirement already satisfied: setuptools in /Users/charolim/.pyenv/versions/3.6.5/envs/cobraenv/lib/python3.6/site-packages
Requirement already satisfied: pip in /Users/charolim/.pyenv/versions/3.6.5/envs/cobraenv/lib/python3.6/site-packages
charolimdeMacBook-Air:~ charolim$ pyenv version
system (set by /Users/charolim/.pyenv/version)
charolimdeMacBook-Air:~ charolim$ pyenv virtualenvs
  3.6.5/envs/cobraenv (created from /Users/charolim/.pyenv/versions/3.6.5)
  cobraenv (created from /Users/charolim/.pyenv/versions/3.6.5)
charolimdeMacBook-Air:~ charolim$ pyenv activate cobraenv
pyenv-virtualenv: prompt changing will be removed from future release. configure `export PYENV_VIRTUALENV_DISABLE_PROMPT=1' to simulate the behavior.
(cobraenv) charolimdeMacBook-Air:~ charolim$
```