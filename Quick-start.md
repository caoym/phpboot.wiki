## 1. Write an api 
Make the dir your-project-dir/apis, and put in HelloWorld.php
```PHP
<?php
/**
 * 
 * @path("/hw")
 */
class HelloWorld
{
    /** 
     * @route({"GET","/"})
     */
    public function doSomething1() {
        return ['msg'=>'Hello World!'];
    }
}
```

## 2. Config it
New file your-project-dir/conf.json
```JSON
{
    "caoym\\phprs\\Router": {
        "properties": {
            "export_apis":true
        }
    }
}  
```
## 3. Download phprs
Copy phprs-restful/lib/* --> your-project-dir/../lib/

## 4. index.php
Create your-project-dir/index.php

```PHP
<?php
use caoym\util\IoCFactory;
use caoym\util\ClassLoader;
    
require_once __DIR__.'/../lib/caoym/AutoLoad.php';
ClassLoader::addInclude(__DIR__.'/apis/');
      
$factory  = new IoCFactory(__DIR__.'/conf.json');
$router = $factory->create('caoym\\phprs\\RouterWithCache');
$router();
```

## 5. Setting webserver
Route RESTful requests to index.php, for example:
    
> Nginx
    
    location / {
        rewrite ^(/.*)?$ /index.php$1 break;
    }
    
> Apache
    
    RewriteEngine on
    RewriteCond %{REQUEST_FILENAME} !-f
    RewriteCond %{REQUEST_FILENAME} !-d
    RewriteCond $1 !^(index\.php)
    RewriteRule ^(.*)$ /index.php/$1 [L]


## 6. Result
Request
> GET http://localhost/hw

Response
> {"msg":"Hello World!"}