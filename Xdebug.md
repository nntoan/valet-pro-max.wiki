Xdebug support is built-in. It works on port `9000` after you enable it.


Enable Xdebug:

```
valet-pro xdebug on
```

Disable Xdebug:

```
valet-pro xdebug off
```


> :warning: Xdebug makes your environment slower. That's why we allow to fully enable / disable it. When not debugging it's best to disable it by running `valet-pro xdebug off`.

## PhpStorm

To use Xdebug with PhpStorm you don't have to configure anything. Just run `valet xdebug on` and click the Xdebug button on the top right:

![xdebug-phpstorm](https://github.com/nntoan/valet-pro-max/blob/master/images/xdebug-phpstorm.png)

Then install [Xdebug helper](https://chrome.google.com/webstore/detail/xdebug-helper/eadndfjplgieldjbigjakmdgkmoaaaoc) for Chrome and enable it when viewing the page you want to use Xdebug on.