Theme-Check is implemented as an LSP server. This means that it integrates pretty well with any editor that has an LSP Client. 

The path to the executable is `$theme-check-root/bin/liquid-server`.

## [dense-analysis/ale](/dense-analysis/ale) Configuration

```viml
" in vimrc (or config/nvim/init.vim) somewhere
let g:ale_linters = {}
let g:ale_linters.liquid = ['liquid-server']
call ale#linter#Define('liquid', {
\   'name': 'liquid-server',
\   'lsp': 'stdio',
\   'executable': $HOME.'/src/github.com/Shopify/theme-check/bin/liquid-server',
\   'project_root': $HOME.'/src/github.com/Shopify/theme-check',
\   'command': '%e',
\})
```