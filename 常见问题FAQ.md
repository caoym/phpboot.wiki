#安装及配置相关


#安全相关  
**1. `20160623`之前的版本由于index.php与`conf.json`文件在同一目录下，可能导致直接输入url下载配置文件**  
答： 按照如下方式设置：
* `20160623`版已修复此问题，请尽快升级至最新版，之前的版本按下面的方式修复；
* 增加php格式文件支持，默认改用php文件配置，避免webserver配置不当导致文件被下载；  
* 将index.php移入public目录，并将php的root配置改成此目录，防止请求访问其他文件；  

#使用相关
**1. 当访问自动生成的接口文档（`http://www.youdomain.com/apis`）时提示错误`{"error":"caoym\\util\\exceptions\\NotFound","message":""}`**  
答：请尝试将网址转换为：`http://www.youdomain.com/apis/`，也就是说加了一个斜线。


