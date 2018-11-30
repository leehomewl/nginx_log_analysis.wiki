Nginx_log_analysis工具工具支持如下的Nginx版本（取决于目前Ngx_Lua支持的Nginx版本）：
  1.13.x (last tested: 1.13.6)
  1.12.x
  1.11.x (last tested: 1.11.2)
  1.10.x
  1.9.x (last tested: 1.9.15)
  1.8.x
  1.7.x (last tested: 1.7.10)
  1.6.x  

安装环境： centos 6/7  

安装方式：
  1 安装LuaJIT-2.1.0
    wget http://luajit.org/download/LuaJIT-2.1.0-beta3.tar.gz
    tar -zxvf LuaJIT-2.1.0-beta3.tar.gz
    cd  LuaJIT-2.1.0-beta3
    make
    make install
    export LD_LIBRARY_PATH=/usr/local/lib:$LD_LIBRARY_PATH
    export LUAJIT_LIB=/usr/local/lib    
    export LUAJIT_INC=/usr/local/include/luajit-2.1
	
  2 安装 Nginx 和 Ngx_Lua:
    wget http://nginx.org/download/nginx-1.12.2.tar.gz
    git clone https://github.com/simpl/ngx_devel_kit.git
    git clone https://github.com/openresty/lua-nginx-module.git
    tar -zxvf nginx-1.12.2.tar.gz
 