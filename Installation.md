Install via composer:

`$ composer require hummerk2/conlayout:dev-master`

Enable module in your application.config.php

````php
<?php
$config = [
    'modules' => [
        'ConLayout', // <--
        'Application',
        '...'
    ]
];
````

Copy `vendor/hummer2k/conlayout/config/con-layout.global.php.dist` to `config/autoload/con-layout.global.php`