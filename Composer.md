Installation of `composer` via Homebrew will always use the latest `php` as a dependency. And that will cause few annoying issues after PHP release new major version.

We **RECOMMENDED** to install Composer manually via the following steps:

```shell
brew uninstall composer

curl -L https://getcomposer.org/installer > composer-setup.php
php composer-setup.php
mv composer.phar $(brew --prefix)/bin/composer

# If you als need Composer v1, otherwise ignore this and delete the composer-setup.php
php composer-setup.php --1
mv composer.phar $(brew --prefix)/bin/composer-v1

# Delete the setup file
php -r "unlink('composer-setup.php');"
```