This page covers the configuration of settings.yml. You can also view the default settings by opening Boss.jar file and viewing the setting files from there. **Keep in mind you can't edit them inside your .jar file.**

> Use UTF-8 encoding. Notepad and Wordpad on Windows is broken. Use [Notepad++](https://notepad-plus-plus.org/download/v7.3.3.html) while on Windows, or [Atom](https://atom.io/) for Windows, Mac and other platforms.

# Folder structure

After the installation, your Boss folder should look like this:

![Boss Folder]()

* **logs/** - A folder containing logged swears, ads, rules violation, chat communication and more.
* **rules/** - A folder storing all rules for individual game parts: global (for everything), for chat, books, signs, etc..
* **settings.yml** - The main configuration file, see below.

## Automatic Update
Boss updates your configuration automatically and seamlessly. However, due to how Bukkit handles the configuration, comments with # are removed when the file is updated. This is managed by Bukkit and there's nothing we can do about.