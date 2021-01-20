Theme-Check is implemented as an LSP server. This means that it integrates pretty well with any editor that has an LSP Client. 

For sublime, you can do this by integrating with the [LSP](https://github.com/sublimelsp/LSP) plugin. 

## Installation 

0. Install Package Control (should already be done)

1. Install `theme-check` (follow instuctions on the README)

1. Install the LSP package

   1. Open the Command Palette (`CMD+Shift+P`)

   2. Type `Install`, select "Package Control: Install Package"

      ![install](https://screenshot.click/11-41-o5afa-66rmf.png)

   3. Type `LSP`, select "LSP"
    
      ![lsp](https://screenshot.click/11-44-k8eic-j4odf.png)

2. Configure the LSP plugin 

   1. Open the Command Palette (`CMD+Shift+P`)

   2. Type `LSP Settings`, select "Preferences: LSP Settings"

      ![settings](https://screenshot.click/11-47-oza2h-5ncru.png)

   3. In a terminal, figure out where `theme-check-language-server` is located.
    
   ```sh
   $ which theme-check-language-server
   ```

   3. Paste the following LSP client config into your LSP settings *and replace `$PATH_TO_THEME_CHECK_LIQUID_SERVER` by your the output of the previous command.*

   ```json
   {
     "clients": {
       "theme-check": {
         "command": [
           "$PATH_TO_THEME_CHECK_LANGUAGE_SERVER"
         ],
         "enabled": true,
         "languageId": "html",
         "scopes": [
           "text.html.basic"
         ],
         "syntaxes": [
           "Packages/HTML/HTML.sublime-syntax"
         ]
       }
     }
   }
   ```

   4. Save the file.

4. Restart Sublime

5. ...

6. Profit! :fire: