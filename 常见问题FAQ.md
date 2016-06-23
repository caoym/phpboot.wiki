#安装及配置相关

#安全相关  
#### 由于index与confi.json文件在同一目录下，可能导致直接输入url下载配置文件。
答： 按照如下方式设置：
* 增加php格式文件支持，默认改用php文件配置，避免webserver配置不当导致文件被下载；  
* 将index.php移入public目录，并将php的root配置改成此目录，防止请求访问其他文件；  


