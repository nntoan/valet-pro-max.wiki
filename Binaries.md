Valet **Pro Max** will automatically install framework specific development binaries.

- [wp-cli](http://wp-cli.org/) available as `wp`
- [n98-magerun](https://github.com/netz98/n98-magerun) available as `magerun`
- [n98-magerun2](https://github.com/netz98/n98-magerun2) available as `magerun2`
- [drush](https://www.drush.org/)
- [shopware-cli](https://github.com/FriendsOfShopware/shopware-cli)
- [shopify-cli](https://github.com/Shopify/cli)

When installing Valet **Pro Max**, you can choose which binary to install by providing them with the parameter `--with-binary` (or short `-b`) for each desired binary. For example;

```shell
valet-pro install -b magerun -b magerun2
```