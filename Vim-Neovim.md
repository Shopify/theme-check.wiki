Theme-Check is implemented as an LSP server. This means that it integrates pretty well with any editor that has an LSP Client. 

If installed via homebrew, the path to the language server should be on your $PATH as `theme-check-liquid-server`

## [dense-analysis/ale](/dense-analysis/ale) Configuration

```viml
" in vimrc (or config/nvim/init.vim) somewhere
let g:ale_linters = {}
let g:ale_linters.liquid = ['liquid-server']
call ale#linter#Define('liquid', {
\   'name': 'liquid-server',
\   'lsp': 'stdio',
\   'executable': $PATH_TO_THEME_CHECK_LIQUID_SERVER_EXECUTABLE,
\   'project_root': $DIRNAME_TO_THEME_CHECK_LIQUID_SERVER_EXECUTABLE,
\   'command': '%e',
\})
```