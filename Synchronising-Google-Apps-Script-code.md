Are you on Linux/Unix? You may want to use an [Eclipse plugin](https://developers.google.com/eclipse/docs/apps_script]. It saves Google Apps Scripts file by file. It syncs them both ways.

On Windows/Mac you may use Google Drive program - feedback needed.

Several Drive clients exist on Linux. However, they don't retrieve an Apps Script as a set of files. Instead, they save it in one JSON file. Hence impossible for local development. See odeke-em/drive#854.

If you need to have `.git` folder outside the code folder, set `GIT_DIR` environment variable and use `git` in shell (commandline). A reverse alternative: Invoke `git --work-tree`.