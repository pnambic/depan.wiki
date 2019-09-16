# Configuring Windows for DepAn Development

If you are developing on Windows, the default settings can lead to some confusing actions.  File encodings and line endings are the primary challenges.  Although git and Eclipse will try to transform the files "correctly", I prefer to simply edit text that is stored with Unix conventions:

* UTF-8 Character Encoding (vs. Windows CP-1252)
* Newline only for end of line (vs. Windows carriage-return + newline) 

In order to ensure these conditions, some configuration state in Git and Eclipse should be checked.

## Git setup

Conventional installation procedures for Git on Window configure it to "automatically" fix line ending.  This is handled setting the `core.autocrlf` configuration option to the value `auto`.

```
git config --global --get core.autocrlf
```
If this property is set to `input`, Git does not transform the bits on pulls or pushes.  In concert with the corresponding Eclipse changes, this allows one to consistently edit the bits that are really checked in.

```
 git config --global core.autocrlf input
```

For normal development, this change only needs to be made once per login account.

## Eclipse setup

If you are developing on Windows, it is essential to configure Eclipse to follow the DepAn source code conventions.  By default, file encodings and line endings are mis-configured in Eclipse on Windows.  Although git and Eclipse will try to transform the files "correctly", it's just better to edit the text with Unix conventions:

* UTF-8 Character Encoding (vs. Windows CP-1252)
* Newline only for end of line (vs. Windows carriage-return + newline) 

When you start a new Eclipse workspace, there are two preference items under *General > Workspace* to change before importing any projects.

| Preferences label | Preference value |
| ------------- | ----------- |
| General > Workspace > Text file encoding | Other: UTF-8 |
| General > Workspace > New text file line delimiter | Other: Unix |

For normal development, these changes need to be made once for each new Eclipse workspace.

Failing to set these properties leads to a number of inconsistency with git and other development tools.  Some care is still necessary to avoid checking in non-conforming text, but *File > Convert Line Delimiters To > Unix* handles most cases.

## Troubleshooting

Despite the preference changes above, some Eclipse functions seem to create files with the platform line separator ("/n/r") instead of the workspace line separator ("/n").  Use the menu item *File > Convert Line Delimiters To > Unix* to convert any file that git reports has converting the line endings.