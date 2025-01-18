## [coc-explorer](https://github.com/weirongxu/coc-explorer)

```vim
let g:sidebar.coc_explorer = #{
\   position: 'left',
\   filter: {nr -> getwinvar(nr, '&filetype') ==# 'coc-explorer'},
\   open: 'CocCommand explorer --no-toggle',
\   close: 'CocCommand explorer --toggle'
\ }
```

## [vista.vim](https://github.com/liuchengxu/vista.vim)

```vim
let g:vista_sidebar_position = 'vertical topleft'
let g:vista_sidebar_width = 40
let g:sidebar.vista = #{
\   position: 'left',
\   filter: {nr -> bufname(winbufnr(nr)) =~ '__vista__'},
\   open: 'Vista',
\   close: 'Vista!'
\ }
```

## [Undotree](https://github.com/mbbill/undotree)

At left side:

```vim
let g:undotree_SetFocusWhenToggle = 1
let g:undotree_SplitWidth = 40
let g:sidebar.undotree = #{
\   position: 'left',
\   filter: {nr -> getwinvar(nr, '&filetype') ==# 'undotree'},
\   open': 'UndotreeShow',
\   close: 'UndotreeHide',
\   move: 0
\ }
```
At bottom side:

```vim
let g:undotree_CustomUndotreeCmd = 'botright split 20new'
let g:undotree_CustomDiffpanelCmd = 'belowright vertical new'
let g:sidebar.undotree = #{
\   position: 'bottom',
\   filter: {nr -> getwinvar(nr, '&filetype') ==# 'undotree'},
\   open: 'UndotreeShow',
\   close: 'UndotreeHide',
\   move: 0
\ }
```

## QuickFix

```vim
let g:sidebar.quickfix = #{
\   position: 'bottom',
\   filter: {nr -> (getwinvar(nr, '&buftype') ==# 'quickfix') && !getwininfo(win_getid(nr))[0]['loclist']},
\   open: 'copen',
\   close: 'cclose'
\ }
```

## Location List

```vim
let g:sidebar.loclist = #{
\   position: 'bottom',
\   filter: {nr -> getwinvar(nr, '&buftype') ==# 'quickfix' && getwininfo(win_getid(nr))[0]['loclist']},
\   open: 'silent! lopen',
\   close: 'silent! lclose'
\ }
```

## [ToggleTerm](https://github.com/akinsho/toggleterm.nvim)

```vim
let g:sidebar.toggleterm = #{
\   position: 'bottom',
\   filter: {nr -> getwinvar(nr, '&filetype') ==# 'toggleterm'},
\   open: 'ToggleTerm',
\   close: 'ToggleTerm'
\ }
```