Settings are maintained here..

   /etc/sysconfig/memcached
Change

# set ram size to 2048 - 2GiB

    CACHESIZE="4096"
Type the following command:

memcached-tool IP_ADDRESS:Port
memcached-tool 127.0.0.1:11211 display
memcached-tool 127.0.0.1:11211 stats