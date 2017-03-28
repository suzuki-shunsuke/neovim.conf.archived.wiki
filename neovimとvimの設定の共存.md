現時点では自分は共有はしておらず別々に管理している。
vimからneovimに移行した際に設定をほぼいちから作り直した。
vimの設定には無駄が多い気がしたので必要なものだけneovimに含めるようにするためである。
現時点でneovimの設定はかなりシンプルになっているが、さほど困っていない。

## vimの設定のディレクトリ構成

```
~/
  .vimrc
  .vim/
    ftplugin
    ...
```

## neovimの設定のディレクトリ構成

```
$XDG_CONFIG_HOME(~/.config)/
  nvim/
    init.vim
    ftplugin
```

## neovimの設定ファイルとしてvimの設定ファイルを使う場合

```
$ ln -s ~/.vim $XDG_CONFIG_HOME/nvim
$ ln -s ~/.vimrc $XDG_CONFIG_HOME/nvim/init.vim
```

こうすると ~/.vim に ~/.vimrcへのシンボリックリンク init.vimが作られるので、.vimをバージョン管理している場合、含めるか.gitignoreする

## vimの設定ファイルとしてneovimの設定ファイルを使う場合

```
$ ln -s $XDG_CONFIG_HOME/nvim ~/.vim
$ ln -s $XDG_CONFIG_HOME/nvim/init.vim ~/.vimrc
```