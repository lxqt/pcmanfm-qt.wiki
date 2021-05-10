# PCManFM-Qt

## General

This document is about advanced and, in some cases, hidden properties or functionalities of PCManFM-Qt.

### Tab DND

Tabs can be reordered by the mouse. In Addition, *if the main view is not split*, they can be detached or moved from one window to another.

When there are more than one tab, to detach a tab, drag and drop it outside all windows of PCManFM-Qt. Then, a new window will be created for the dropped tab.

To move a tab to another window, drag and drop it into that window. If the source window has only one tab, it will disappear after the tab is moved.

### Permanently Deleting Files

If GVFS Trash support is installed, to delete a file permanently — in contrast to moving it into Trash — use `Shift + Delete`.

If you do not want Trash at all, you could uncheck Preferences → Behavior → File operations → Move deleted files to "trash bin" instead of erasing from disk.

### Forward/backward History

Each tab of PCManFM-Qt has a forward/backward history. To access and use it, right click the "Go Back" and "Go Forward" buttons on the tool bar. You can move through the history by clicking the items of the right click menu.

### Changing Folder Icons

The icon of a folder can be changed in the *File Properties* dialog. Show *File Properties* by right clicking the folder and clicking *Properties* or by selecting it and pressing `Alt + Enter/Return`. There is a button on the top left of the `General` page. If you click it, a file dialog will be opened inside your active icon theme, where you can choose a customized icon for that folder.

To remove the customized icon of a folder, open it, show the hidden files inside it and delete the hidden file named `.directory`.

Icons of files cannot be changed because they show their mime types. they depend on the active icon theme.

### Hiding Items Without Renaming Them

### Custom Actions
