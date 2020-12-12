Theme-Check is implemented as an LSP server. This means that it integrates pretty well with any editor that has an LSP Client. 

For sublime, you can do this by integrating with the [LSP](https://github.com/sublimelsp/LSP) plugin. 

## Installation 

0. Install Package Control (should already be done)

1. Install `theme-check`

   ```bash
   dev clone theme-check && dev up
   ```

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

   3. Paste the following LSP client config into your LSP settings *and replace `$YOUR_USERNAME` by your username.*

   ```json
   {
     "clients": {
       "theme-check": {
         "command": [
           "/Users/$YOUR_USERNAME/src/github.com/Shopify/theme-check/bin/liquid-server"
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