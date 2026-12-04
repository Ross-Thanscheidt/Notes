---
title: Joplin Notes
tableOfContents:
  maxHeadingLevel: 4
---

## Appearance

### Customize Vim Cursor Color

The default cursor color in Vim (Normal mode) is green.  
This is how you can change the color to the purple (`#744da9`) matching the Dracula Theme.

<details>
    <summary>Customize Vim Cursor Color</summary>

- Go to **Tools → Options → Appearance → Show Advanced Settings**
- Click on **Custom stylesheet for Joplin-wide app styles** to edit `userchrome.css`

```js title="~/.config/joplin-desktop/userchrome.css"
/* For styling the entire Joplin app (except the rendered Markdown, which is defined in `userstyle.css`) */

/* Vim Normal/Visual Mode Block Cursor (CodeMirror 6 - Modern Joplin) */
.cm-fat-cursor {
    background-color: #744da9 !important;
        color: #ffffff !important; /* Color of the text character inside the block */
}

/* Vim Insert Mode Thin Line Cursor (CodeMirror 6 - Modern Joplin) */
.cm-cursor {
    border-left-color: #ffffff !important;
}

/* Fallback for older Joplin versions (CodeMirror 5) */
.cm-fat-cursor .CodeMirror-cursor,
.cm-animate-fat-cursor {
    background-color: #744da9 !important;
}
```

- Fully restart Joplin to load custom CSS on startup  
  (go to **File → Quit** or `Ctrl`+`Q` in Windows)
</details>

## Keyboard Shortcuts ⌨

Go to **Tools → Options → Keyboard Shortcuts** to view list of Commands and Keyboard Shortcuts.  
Some of the default Keyboard Shortcuts don't work if you are in the **Vim** Keyboard Mode.  
Go to **Tools → Options → Editor → Show Advanced Settings** for the Keyboard Mode setting.

| Keyboard Shortcut  | Description |
| :---               | :---|
| `F1`               | Go to Website and documentation |
| `Ctrl`+`,`         | Tools → Options |
| `Ctrl`+`N`         | New note |
| `Ctrl`+`T`         | New to-do |
| `Ctrl`+`Shift`+`F` | Search in current note (normally `Ctrl`+`F`) |
| `F6`               | Search in all notes |
| `Alt`+`Shift`+`P`  | Goto Anything (normally `Ctrl`+`P`) |
| `Ctrl`+`Shift`+`S` | Focus: Sidebar |
| `Ctrl`+`Shift`+`L` | Focus: Note list |
| `Ctrl`+`Shift`+`B` | Focus: Note body |
| `Ctrl`+`Shift`+`N` | Focus: Note title |
| `Ctrl`+`Shift`+`O` | Focus: Toolbar |
| `Ctrl`+`M`         | Toggle editor tab key navigation |
| `Ctrl`+`Shift`+`M` | Toggle menu bar |
| `F10`              | Toggle sidebar |
| `F11`              | Toggle note list |
| `Ctrl`+`Alt`+`E`   | Toggle editors |
| `Ctrl`+`L`         | Toggle editor layout (view Markdown rendered) |
| `Ctrl`+`Shift`+`E` | Toggle external editing (normally `Ctrl`+`E`) |
| `Ctrl`+`Shift`+`T` | Insert time |
| `Ctrl`+`S`         | Synchronize |

Source: [Shortcuts Overview](https://discourse.joplinapp.org/t/shortcuts-overview/3713)

## Searching

Example                     | Description
:---                        | :---
`cat`                       | Returns notes with the exact word<br />(not substring like `cataclysmic` or `prevaricate`)
`swim*`                     | Returns notes with `swim`, `swimming`, `swimsuit`, etc<br />(wildcard can only be at the end)
`cat dog`                   | Returns notes having both `cat` and `dog` in any order
`any:1 cat dog`             | Returns notes having either `cat` or `dog`
`"shopping list"`           | Searches for the exact phrase<br />(does not match "going shopping with my list")
`-spam`                     | Returns notes that do not contain the word `spam`
`office -trash`             | Returns notes that have `office` but not `trash`
`/"- [ ]"`                  | Returns notes that contain unchecked boxes<br />(uses **basic search** so symbols are not ignored)
`title:"hello world"`       | Title contains `hello` and `world` in any order
`title:hello -body:world`   | Title contains `hello` and body does not contain `world`
`tag:office`                | Searches for notes having the `office` tag
`tag:office tag:important`  | Searches for notes having both tags
`tag:office -tag:spam`      | Searches for notes with `office` tag but not `spam` tag
`any:1 tag:office tag:spam` | Searches for notes with either tag
`tag:be*ful`                | Selects notes having tags selected using wildcards
`tag:*`                     | Returns all notes that have tags
`-tag:*`                    | Returns all notes that do not have tags
`notebook:books`            | Limits the scope within `books` and all its subnotebooks
`notebook:wheel*time`       | Does a wildcard search
`created:20261203`          | Returns notes created on or after December 3, 2026
`updated:20261203`          | Returns notes updated before December 3, 2026
`created:20261203`<br />` -created:20270101` | Returns notes created between December 3, 2026<br />and before January 1, 2027
`type:note`                 | Returns all notes
`type:todo`                 | Returns all todos

Source: [Using Joplin - Searching](https://joplinapp.org/help/apps/search/)

## Joplin Plugins

### [Extra Markdown editor settings](https://joplinapp.org/plugins/plugin/io.github.personalizedrefrigerator.codemirror6-settings/)

Line numbers, code folding, space highlighting, word count, and other options for the editor.

- By [Henry Heino](https://joplinapp.org/plugins/plugin/io.github.personalizedrefrigerator.codemirror6-settings/?search=author%3D%22Henry%20Heino%22%20max-results%3D20)

<details>
    <summary>My Plugin Settings Preferences</summary>

- Go to **Tools → Options → Extra editor settings**
- Check **Show line numbers**
- Check **Highlight the gutter for the active line**
- Check **Highlight active line**
- Check **Highlight trailing spaces**
- Check **Highlight selection matches**
- Check **Highlight matching brackets**
</details>

### [Rich Tables](https://joplinapp.org/plugins/plugin/com.bwat47.rich-tables/?from-tab=editor)

A Joplin plugin to provide table rendering and table editing in the Markdown editor.

- By [bwat47](https://joplinapp.org/plugins/plugin/com.bwat47.rich-tables/?search=author%3D%22bwat47%22%20max-results%3D20)
- [GitHub Repository](https://github.com/bwat47/joplin-rich-tables)

<details>
    <summary>To Use This Plugin</summary>

- Go to **Tools → Options → Editor**
- Uncheck **Markdown editor: Interactive table editing**
- Go to **Tools → Options → Editor → Show Advanced Settings**
- Select **Default** for **Keyboard Mode**
</details>

<details>
    <summary>Keyboard Shortcuts</summary>

| Keyboard Shortcut            | Description |
| :---                         | :---|
| `Alt`+`Shift`+`T`            | Insert Table |
| `Alt`+`Shift`+ ↑ / ↓         | Insert Row Above/Below |
| `Alt`+`Shift`+ ←/→           | Insert Column Left/Right |
| `Alt`+`Shift`+`D`/`C`        | Delete/Clear Row |
| `Ctrl`+`Alt`+`Shift`+`D`/`C` | Delete/Clear Column |
| `Ctrl`+`Alt`+ ↑ / ↓          | Move Row Up/Down |
| `Ctrl`+`Alt`+ ←/→            | Move Column Left/Right |
| `Alt`+`Shift`+ `Q`/`W`/`E`   | Align Left/Center/Right |
| `Alt`+`Shift`+ `/`           | Toggle Table Source Mode<br />(**Tools → Options → Keyboard Shortcuts**) |
</details>

### Legacy Editor Plugins

These Joplin Plugins were written for CodeMirror 5 and are not compatible with CodeMirror 6, which has been the default since Joplin 3.1.x:
- Go to **Tools → Options → Editor → Show Advanced Settings**
- Check **Use the legacy Markdown editor**

#### [CodeMirror Options](https://joplinapp.org/plugins/plugin/joplin.plugin.cmoptions/)

Adds some markdown editor options to Joplin's settings, such as line numbers and line wrapping.

- By [FelisDiligens](https://joplinapp.org/plugins/plugin/joplin.plugin.cmoptions/?search=author%3D%22FelisDiligens%22%20max-results%3D20)

<details>
    <summary>My Plugin Settings Preferences</summary>

- Go to **Tools → Options → CodeMirror Options**
- Check **Show line numbers**
- Check **Relative line numbers**
</details>

## Joplin Resources

- [JoplinApp.org](https://www.joplinapp.org/)
- [Joplin Plugins](https://www.joplinapp.org/plugins/)
- [Getting started with plugin development](https://joplinapp.org/help/api/get_started/plugins)
