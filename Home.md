# Basic informations

Main goal is to keep it simple and lightweight. You can use framework project structure how it is and add your files directly into it. Or you can keep this framework somewhere else and keep your application clean. Also this way you can have multiple projects using the same core. You only need to include `init.php` file to make it work.

If you need to just load the framework without executing controllers logic, write `$autorun = false;` before init.php include. Framework main Dragon class instance is available in variable `$app`.

### Framework requires:
- short_open_tag = On

## Main info
- [[Directory structure]]
- [[Config]]
- [[Assets]]
- [[Routing]]
- [[Views and elements]]

## Additional info
- [[Database]]
- [[CLI]]
- [[Emails]]

## Others
- [[Global constants]]
- [[Debug]]