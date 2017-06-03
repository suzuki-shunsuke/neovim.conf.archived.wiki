* https://github.com/Shougo/deoplete.nvim
* https://github.com/zchee/deoplete-jedi
* https://github.com/davidhalter/jedi
* https://github.com/zchee/deoplete-jedi/wiki/Setting-up-Python-for-Neovim
* https://github.com/pyenv/pyenv-virtualenv#activate-virtualenv

## pyenv-virtualenvのインストール

```
$ ghq get https://github.com/pyenv/pyenv-virtualenv
$ ln -s $(ghq root)/github.com/pyenv/pyenv-virtualenv $(pyenv root)/plugins/pyenv-virtualenv
```

neovim用のvirtualenvの作成

```
$ pyenv virtualenv 3.6.1 neovim
$ pyenv activate neovim
$ pip install neovim jedi
```

vimでneovim用のvirtualenvを参照するようにする

```
let g:python3_host_prog = $PYENV_ROOT . '/versions/neovim/bin/python'
```