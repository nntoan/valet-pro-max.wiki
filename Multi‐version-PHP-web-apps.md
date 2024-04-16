Isolation is a major feature introduced since Laravel Valet 3.0, which introduces running multiple versions of PHP in Valet applications side-by-side.

> 🆕 Official Announcement can be found here: https://laravel-news.com/laravel-valet-3-0-0

## Usage

```shell
cd path/to/app
 
# Isolate the current project
valet-pro isolate php@7.4
 
# Isolate a site by name
# This command will also install the PHP version
# if it's not already installed.
valet-pro isolate --site=example php@8.1
```

