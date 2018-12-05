git代码

修改Nginx/OpenResty配置文件

如果是  OpenResty可以注释掉如下  lua_package_cpath "/opt/nginx/c_modules/?.so;;";


获取upstream名字，$proxy_host 


修改 log配置文件

注意 http_block.conf中包含了指定的目录位置，如果有修改需要一起同步修改


6 安装完成后，可以使用测试数据验证功能是否正常
https://github.com/leehomewl/nginx_log_analysis/wiki/%E9%AA%8C%E8%AF%81%E6%A8%A1%E5%9D%97%E5%AE%89%E8%A3%85%E6%98%AF%E5%90%A6%E6%88%90%E5%8A%9F