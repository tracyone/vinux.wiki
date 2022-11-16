
<!-- vim-markdown-toc GFM -->

* [feature config](#feature-config)
    * [Enable & disable feature dynamically](#enable--disable-feature-dynamically)
    * [Writing feature](#writing-feature)
    * [Tools feature](#tools-feature)
    * [Frontend feature](#frontend-feature)
    * [Complete feature](#complete-feature)
    * [Airline feature](#airline-feature)
    * [Plugins auto install feature](#plugins-auto-install-feature)
    * [Fun feature](#fun-feature)
    * [Edit feature](#edit-feature)
    * [Language C feature](#language-c-feature)
    * [Jump feature](#jump-feature)
    * [LSP feature](#LSP-feature)

<!-- vim-markdown-toc -->

# feature config

After installed vinux, you will find `feature.vim` in `~/.vim/`.

Open feature.vim, following features can be configed:

```vim
let g:vinux_coding_style.cur_val='linux'
let g:feat_enable_writing=1
let g:feat_enable_tools=1
let g:feat_enable_airline=0
let g:vinux_plugin_dir.cur_val='/Users/tracyone/.vim/bundle/'
let g:feat_enable_frontend=1
let g:fuzzy_matcher_type.cur_val='cpsm'
let g:enable_auto_plugin_install.cur_val='on'
let g:feat_enable_vim=1
let g:git_plugin_name.cur_val='vim-fugitive'
let g:enable_powerline_fonts.cur_val='off'
let g:feat_enable_edit=1
let g:grepper_plugin.cur_val='neomake-multiprocess'
let g:feat_enable_c=1
let g:tagging_program.cur_val='cscope'
let g:feat_enable_jump=1
let g:feat_enable_basic=1
let g:ctrlp_caching_type.cur_val='limit'
let g:feat_enable_fun=1
let g:enable_sexy_mode.cur_val='off'
let g:feat_enable_gui=1
let g:feat_enable_tmux=1
let g:fuzzysearcher_plugin_name.cur_val='fzf'
let g:complete_plugin_type.cur_val='ncm2'
let g:feat_enable_complete=1
let g:feat_enable_markdown=1
let g:feat_enable_zsh=1
let g:feat_enable_git=1
let g:feat_enable_help=1
let g:vinux_version='vinux V1.0.6 @8.1.1517'
```

There are two kind of variable:

1. variables for enabling feature which prefix is `g:feat_enable_`. Set `1` to enable, `0` to disable
2. variables for controlling some detail of feature or global settings which suffix is `.cur_val`. Use `tab` to select candidates option.

Following sections are the detail of these variables.

## Enable & disable feature dynamically

You can edit `feature.vim` manually, but I am too lazy to do it

Keymap:

`<SPC>fe`: enable feature dynamically.

`<SPC>fd`: disable feature dynamically.

By default, vinux will use ctrlp to filter the features.

[![asciicast](https://asciinema.org/a/252562.svg)](https://asciinema.org/a/252562)

## Writing feature

To enable this feature, just edit `feature.vim` and change following line:

```vim
let g:feat_enable_writing=1
```

After enable this feature, you can:

1. You can focus your writing using [junegunn/goyo.vim](https://github.com/junegunn/goyo.vim)
2. You can edit org file and manager your todo list

1. [junegunn/goyo.vim](https://github.com/junegunn/goyo.vim)
2. [jceb/vim-orgmode](https://github.com/jceb/vim-orgmode)
3. [tpope/vim-speeddating](https://github.com/tpope/vim-speeddating)
4. [chrisbra/NrrwRgn](https://github.com/chrisbra/NrrwRgn)
5. [tracyone/utl.vim](https://github.com/tracyone/utl.vim)

## Tools feature

To enable this feature, just edit `feature.vim` and change following line:

```vim
let g:feat_enable_tools=1
```

1. [crunch.vim](https://github.com/arecarn/vim-crunch).A Calculator.
2. [vim-youdao-translater](https://github.com/ianva/vim-youdao-translater).
3. [DrawIt](https://github.com/vim-scripts/DrawIt)
4. [renamer.vim](https://github.com/qpkorr/vim-renamer)
5. [vinarise.vim](https://github.com/Shougo/vinarise.vim)
6. [vim-gtfo](https://github.com/justinmk/vim-gtfo)
7. [fencview](https://github.com/mbbill/fencview)
8. [dictionary.vim](https://github.com/itchyny/dictionary.vim)
9. [fedorenchik/VimCalc3](https://github.com/fedorenchik/VimCalc3)

## Frontend feature

To enable this feature, just edit `feature.vim` and change following line:

```vim
let g:feat_enable_frontend=1
```

1. [mattn/emmet-vim](https://github.com/mattn/emmet-vim)
2. [hail2u/vim-css3-syntax](https://github.com/hail2u/vim-css3-syntax)
3. [cakebaker/scss-syntax.vim](https://github.com/cakebaker/scss-syntax.vim)
4. [othree/html5.vim](https://github.com/othree/html5.vim)
5. [moll/vim-node](https://github.com/moll/vim-node)
6. [maksimr/vim-jsbeautify](https://github.com/maksimr/vim-jsbeautify)
7. [tmhedberg/SimpylFold](https://github.com/tmhedberg/SimpylFold)


## Complete feature

To enable code complete feature

```vim
let g:feat_enable_complete=1
```

By default, [YouCompleteMe](https://github.com/alexrao/YouCompleteMe) is the default complete plugin, You can change it by modifying following variable:

```vim
let g:complete_plugin_type.cur_val='ncm2'
```

Following value are the candidates:

1. `YouCompleteMe` for [Valloric/YouCompleteMe](https://github.com/Valloric/YouCompleteMe), vim or neovim should enable +python or + python3 feature
2. `clang_complete` for [xavierd/clang_complete](https://github.com/xavierd/clang_complete)
3. `neocomplete` for [Shougo/neocomplete](https://github.com/Shougo/neocomplete.vim), vim8 & neovim nightly should enable +lua feature, 
4. `asyncomplete.vim` for [prabirshrestha/asyncomplete.vim](https://github.com/prabirshrestha/asyncomplete.vim), vim8 & neovim nightly
5. `deoplete.nvim` for [Shougo/deoplete.nvim](https://github.com/Shougo/deoplete.nvim), vim8 & neovim nightly
6. `ncm2` for [ncm2/ncm2](https://github.com/ncm2/ncm2), vim8 & neovim nightly
7. `supertab` for [supertab](https://github.com/ervandew/supertab), fallback option
8. `nvim-cmp` for [hrsh7th/nvim-cmp](https://github.com/hrsh7th/nvim-cmp), neovim only

## Airline feature

![screenshot for airlien](https://user-images.githubusercontent.com/4246425/28780844-c84380a2-763a-11e7-9044-64d7b5e99e5b.png)

To enable this feature, just edit `feature.vim` and change following line:

```vim
let g:feat_enable_airline =1

```

To enable power line font:

```vim
let g:airline_powerline_fonts=1
```

Of course you need to install power line font:[YaHei-Consolas-Hybrid-For-Powerline](https://github.com/Magnetic2014/YaHei-Consolas-Hybrid-For-Powerline)


## Plugins auto install feature

## Fun feature

If you enable this feature, Vim will lock every 25mins and unlock 2 mins after locked.

Password is current date, ie. **20180820**

## Edit feature

## Language C feature

## Jump feature

To enable `jump` feature:(jump between files,lines,charactors...)

```vim
let g:feat_enable_jump=1
```

There are two option to set the detail of `jump` feature.

Set the matcher of fuzzy searcher for speeding up filter speed.
```vim
let g:fuzzy_matcher_type.cur_val='cpsm'
```


Set the fuzzy searcher's plugin, default is `ctrlp`. Support `ctrlp`, `leaderf`, `denite.nvim` and `fzf`

```vim
let g:fuzzysearcher_plugin_name.cur_val='fzf'
```

1. [easymotion/vim-easymotion](https://github.com/easymotion/vim-easymotion), jump between charactors
2. [t9md/vim-choosewin](https://github.com/t9md/vim-choosewin), jump between window
3. [MattesGroeger/vim-bookmarks](https://github.com/MattesGroeger/vim-bookmarks), jump between bookmarks
4. [ronakg/quickr-preview.vim](https://github.com/ronakg/quickr-preview.vim), preview quickfix

## LSP feature

To enable `LSP`(Language Server Protocol) feature: 

```vim
let g:feat_enable_lsp=1
```

In the case of vim and older version of neovim, following plugin are used:

[prabirshrestha/vim-lsp](https://github.com/prabirshrestha/vim-lsp): lsp protocol parse

[mattn/vim-lsp-settings](https://github.com/mattn/vim-lsp-settings): Auto configurations for Language Servers for vim-lsp.

There are some complete plugins support lsp feature, see [Complete feature](#complete-feature) for detail.

1. asyncomplete.vim
2. deoplete.nvim
3. ncm2

open file and Use following command to install lsp server of correspond filetype

```vim
:LspInstallServer
```

In the case of neovim 0.5+, following plugin are used:

[neovim/nvim-lspconfig](https://github.com/neovim/nvim-lspconfig): neovim's built-in lsp config

[williamboman/nvim-lsp-installer](https://github.com/williamboman/nvim-lsp-installer): It adds the missing :LspInstall <language> command to conveniently install language servers.

[folke/trouble.nvim](https://github.com/folke/trouble.nvim): A pretty list for showing diagnostics, references, telescope results


open file and Use following command to install lsp server of correspond filetype

```vim
:LspInstall <server>
```

There are some complete plugins support neovim's built-in lsp feature, see [Complete feature](#complete-feature) for detail.

1. nvim-cmp
2. deoplete.nvim

