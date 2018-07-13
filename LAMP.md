安装环境操作说明，可以参考该文档，安装必要的LAMP生产环境。

## 异常
```
yum remove epel-release
```
## 安装AMP
```
rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm
rpm -Uvh https://centos7.iuscommunity.org/ius-release.rpm
yum -y remove mariadb-libs
yum -y install \
httpd24u.x86_64 0:2.4.33-3.ius.centos7 \
httpd24u-mod_ssl-2.4.33-3.ius.centos7 \
httpd24u-tools.x86_64 0:2.4.33-3.ius.centos7 \
mariadb101u-server.x86_64 1:10.1.32-1.ius.centos7 \
php72u-cli.x86_64 0:7.2.6-1.ius.centos7 \
php72u-fpm.x86_64 0:7.2.6-1.ius.centos7 \
php72u-fpm-httpd.noarch 0:7.2.6-1.ius.centos7 \
php72u-gd.x86_64 0:7.2.6-1.ius.centos7 \
php72u-json.x86_64 0:7.2.6-1.ius.centos7 \
php72u-mbstring.x86_64 0:7.2.6-1.ius.centos7 \
php72u-mysqlnd.x86_64 0:7.2.6-1.ius.centos7 \
php72u-opcache.x86_64 0:7.2.6-1.ius.centos7 \
php72u-pdo.x86_64 0:7.2.6-1.ius.centos7 \
php72u-pecl-imagick.x86_64 0:3.4.3-1.ius.centos7 \
php72u-pecl-memcached.x86_64 0:3.0.4-2.ius.centos7 \
php72u-xml.x86_64 0:7.2.6-1.ius.centos7 \ 
&& yum versionlock add \
httpd24u* \
php72u* \
```
## 修改Apache配置文件
```
mv \
/etc/httpd/conf.d/ssl.conf \
/etc/httpd/conf.d/ssl.conf.off \
&& truncate -s 0 \
/etc/httpd/conf.d/autoindex.conf \
&& chmod 444 \
/etc/httpd/conf.d/autoindex.conf \
&& truncate -s 0 \
/etc/httpd/conf.d/welcome.conf \
&& chmod 444 \
/etc/httpd/conf.d/welcome.conf \
&& { \
echo ''; \
echo '#'; \
echo '## Custom configuration'; \
echo '#'; \
echo 'ServerName localhost'; \
echo 'KeepAlive On'; \
echo 'MaxKeepAliveRequests 200'; \
echo 'KeepAliveTimeout 2'; \
echo 'ExtendedStatus Off'; \
echo 'Options -Indexes'; \
echo 'ServerSignature Off'; \
echo 'ServerTokens Prod'; \
echo 'TraceEnable Off'; \
echo 'UseCanonicalName On'; \
echo 'UseCanonicalPhysicalPort On'; \
} >> /etc/httpd/conf/httpd.conf
```
## 禁用不需要的Apache模块
```
sed -i \
-e 's~^\(LoadModule .*\)$~#\1~g' \
-e 's~^#\(LoadModule mime_module .*\)$~\1~' \
-e 's~^#\(LoadModule log_config_module .*\)$~\1~' \
-e 's~^#\(LoadModule setenvif_module .*\)$~\1~' \
-e 's~^#\(LoadModule status_module .*\)$~\1~' \
-e 's~^#\(LoadModule authz_host_module .*\)$~\1~' \
-e 's~^#\(LoadModule dir_module .*\)$~\1~' \
-e 's~^#\(LoadModule alias_module .*\)$~\1~' \
-e 's~^#\(LoadModule expires_module .*\)$~\1~' \
-e 's~^#\(LoadModule deflate_module .*\)$~\1~' \
-e 's~^#\(LoadModule headers_module .*\)$~\1~' \
-e 's~^#\(LoadModule alias_module .*\)$~\1~' \
-e 's~^#\(LoadModule version_module .*\)$~\1~' \
-e 's~^#\(LoadModule unixd_module .*\)$~\1~' \
-e 's~^#\(LoadModule authz_core_module .*\)$~\1~' \
-e 's~^#\(LoadModule proxy_module .*\)$~\1~' \
-e 's~^#\(LoadModule proxy_fcgi_module .*\)$~\1~' \
/etc/httpd/conf.modules.d/00-base.conf \
/etc/httpd/conf.modules.d/00-dav.conf \
/etc/httpd/conf.modules.d/00-lua.conf \
/etc/httpd/conf.modules.d/00-proxy.conf \
```
## 修改Limit
```
{ \
echo ''; \
echo -e '@apache\tsoft\tnproc\t85'; \
echo -e '@apache\thard\tnproc\t170'; \
} >> /etc/security/limits.conf
```
## 修改PHP配置文件
```
cp -pf \
/etc/php.d/00-php.ini \
/etc/php.d/00-php.ini.default \
&& cp -pf \
/etc/php.d/10-opcache.ini \
/etc/php.d/10-opcache.ini.default \
&& cp -pf \
/etc/php-fpm.conf \
/etc/php-fpm.conf.default \
&& cp -pf \
/etc/php-fpm.d/www.conf \
/etc/php-fpm.d/www.conf.default \
&& cp -pf \
/etc/httpd/conf.d/php-fpm.conf \
/etc/httpd/conf.d/php-fpm.conf.default \
&& sed -i \
-e 's~^;\(user_ini.filename =\)$~\1~g' \
-e 's~^;\(cgi.fix_pathinfo=1\)$~\1~g' \
-e 's~^;\(date.timezone =\)$~\1 UTC~g' \
-e 's~^\(expose_php = \)On$~\1Off~g' \
-e 's~^;\(realpath_cache_size = \).*$~\14096k~' \
-e 's~^;\(realpath_cache_ttl = \).*$~\1600~' \
/etc/php.d/00-php.ini \
&& sed -i \
-e 's~^;\(opcache.enable_cli=\).*$~\11~g' \
-e 's~^\(opcache.max_accelerated_files=\).*$~\132531~g' \
-e 's~^;\(opcache.validate_timestamps=\).*$~\10~g' \
/etc/php.d/10-opcache.ini
&& sed -i \
-e 's~^user = php-fpm$~user = apache~' \
-e 's~^group = php-fpm$~group = apache~' \
-e 's~^listen = 127.0.0.1:9000$~;listen = 127.0.0.1:9000~' \
-e 's~^;listen = /run/php-fpm/www.sock$~listen = /run/php-fpm/www.sock~' \
-e 's~^;listen.owner = root$~listen.owner = apache~' \
-e 's~^;listen.group = root$~listen.group = apache~' \
-e 's~^pm.max_children = 50$~pm.max_children = 64~' \
-e 's~^\(php_admin_value\[error_log\].*\)$~;\1~' \
-e 's~^\(php_admin_flag\[log_errors\].*\)$~;\1~' \
-e 's~^\(php_value\[session.save_handler\].*\)$~;\1~' \
-e 's~^\(php_value\[session.save_path\].*\)$~;\1~' \
-e 's~^\(php_value\[soap.wsdl_cache_dir\].*\)$~;\1~' \
/etc/php-fpm.d/www.conf \
&& sed -i \
-e 's~^\([ \t]*\)\(SetHandler "proxy:fcgi:.*\)$~\1#\2~' \
-e 's~^\([ \t]*\)#\(SetHandler "proxy:unix:.*\)$~\1\2~' \
/etc/httpd/conf.d/php-fpm.conf
```
## MariaDB配置
```
[mysqld]
performance_schema = off
```
## 磁盘挂载
```
mkfs.ext4 /dev/vdb
echo '/dev/vdb /home ext4 defaults 0 0' >> /etc/fstab
mount -a
```
## 开机启动
```
systemctl enable httpd
systemctl enable php-fpm
systemctl enable mariadb
```
## 其他
```
yum install memcached
systemctl enable memcached
```
## 补充
```
fpm-php:
log_level = error
php:
error_reporting = E_ERROR
enable exec
apache:
LogLevel error
```