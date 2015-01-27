If you are using Semantic UI there could be a need to disable loading Bootstrap which is loading by default for all frontend & backend applications.

To do so in config file of application you should add in components section configuration for `assetManager`:
```php
'assetManager' => [
    'bundles' => [
        'yii\bootstrap\BootstrapPluginAsset' => [
            'js'=>[]
        ],
        'yii\bootstrap\BootstrapAsset' => [
            'css' => [],
        ],

    ],
],
```