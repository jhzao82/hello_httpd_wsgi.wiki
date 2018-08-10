Settings are maintained here..

   /etc/sysconfig/memcached

Change

    CACHESIZE="4096"

Type the following command:

memcached-tool IP_ADDRESS:Port

memcached-tool 127.0.0.1:11211 display

memcached-tool 127.0.0.1:11211 stats

```<?php
$connect = new Memcached;  //声明一个新的memcached链接
$connect->setOption(Memcached::OPT_COMPRESSION, false); //关闭压缩功能
$connect->setOption(Memcached::OPT_BINARY_PROTOCOL, true); //使用binary二进制协议
$connect->setOption(Memcached::OPT_TCP_NODELAY, true); //重要，php memcached有个bug，当get的值不存在，有固定40ms延迟，开启这个参数，可以避免这个bug
$connect->addServer('aaaaaaaaaa.m.yyyyyyyyyyy.ocs.aliyuncs.com', 11211); //添加OCS实例地址及端口号
$connect->setSaslAuthData('aaaaaaaaaa', 'password'); //设置OCS帐号密码进行鉴权，如已开启免密码功能，则无需此步骤；新版OCS的username为实例id
$connect->set("hello", "world");
echo 'hello: ',$connect->get("hello");
$connect->quit();
?>```