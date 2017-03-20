## A Snippet to Open All `settings.cson` in Batch

It's a tiny util script to save time for translators or developers

```coffee
# 1. rename projRoot to your path
# 2. copy following to your init.config

atom.commands.add 'atom-text-editor', 'i18n-dev:open-all-settings-cson', ->
  return unless editor = atom.workspace.getActiveTextEditor()
  editorElement = atom.views.getView(editor)

  path = require('path')
  fs = require('fs')

  projRoot = '/PATH/TO/ATOM-I18N'  # NOTE enter your path
  locales = fs.readdirSync(path.join(projRoot, 'def'))
  fileName = 'settings.cson'

  csons = locales.map((locale) => path.join(projRoot, 'def', locale, fileName))

  # open files in sequential order
  initPromise = new Promise((resolve, reject) => resolve("start"))
  csons.reduce((cur, nextCson) =>
    cur.then(() => atom.workspace.open(nextCson))
  , initPromise)
```

Review:
  - you can customize `fileName` to extend this script
  - it's a good change to practice `Promise` and array proto functions : ]