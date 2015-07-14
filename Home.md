# 注意事項

このドットファイルを使うためには先に次のことをして置かなければならない。
そしてそもそも現在、このドットファイルはMacしか使えない。（PowerLineとかtmuxの都合で）

## 1.PowerLineの設定
 
[PowerLineの導入](http://qiita.com/tkhr/items/8cc17c02dea1803be9c6)

## 2.PowerLineに対応した文字の利用（Ricty）

[Rictyの入れ方](http://qiita.com/__mick/items/0c570471421fe2f98606)

## 3.tmuxでコピーモードのクリップボート共有するには```reattach-to-user-namespace```が必要

```
brew install reattach-to-user-namespace
```

## 4.```nathanaelkane/vim-indent-guides```はvimrcでcolorschemeを明示的に指定してやらないと動かなかった
```
nathanaelkane/vim-indent-guides
~~
colorscheme default
let g:indent_guides_enable_on_vim_startup = 1$
```