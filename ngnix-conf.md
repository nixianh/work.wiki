nginx优雅重启
 /usr/local/nginx/sbin/nginx -s reload  



#/usr/local/nginx/conf/nginx.conf
```c
user root;
worker_processes auto;
pid /run/nginx.pid;

events {
        worker_connections 768;
        # multi_accept on;
}

http {

        ##
        # Basic Settings
        ##

        sendfile on;
        tcp_nopush on;
        tcp_nodelay on;
        keepalive_timeout 1800;
        types_hash_max_size 2048;
        # server_tokens off;

        # server_names_hash_bucket_size 64;
        # server_name_in_redirect off;

        include /usr/local/nginx/conf/mime.types;
        default_type application/octet-stream;
         client_max_body_size 50M;
         upstream yang_check{
                 server 10.175.45.20:58080 max_fails=3  fail_timeout=600s;
                 server 10.175.45.20:58081 max_fails=3  fail_timeout=600s;
                 server 10.252.29.162:8080 max_fails=3  fail_timeout=600s;
                 #server 192.168.10.14:80  down;
                 #server 192.168.10.15:8009  max_fails=3  fail_timeout=20s;
                 #server 192.168.10.16:8080;
         }
         upstream xsd2yang_vms{
                 server 10.175.45.20:58090 max_fails=3  fail_timeout=600s;
                 server 10.175.45.20:58091 max_fails=3  fail_timeout=600s;
                 #server 10.252.29.162:8080 max_fails=3  fail_timeout=600s;
                 #server 192.168.10.14:80  down;
                 #server 192.168.10.15:8009  max_fails=3  fail_timeout=20s;
                 #server 192.168.10.16:8080;
         }
         upstream yang_dep{
                 server 10.175.45.20:18082 max_fails=3  fail_timeout=600s;
                 #server 192.168.10.14:80  down;
                 server 192.168.10.15:8009  max_fails=3  fail_timeout=600s;
                 #server 192.168.10.16:8080;
         }
server {
        listen 8080 ;
        server_name _;
        proxy_next_upstream http_502 http_504 http_404 error timeout invalid_header;
        proxy_connect_timeout 5s;
        proxy_read_timeout            1800s;
        proxy_send_timeout            1800s;

        location /{
                proxy_pass      http://yang_check;
                proxy_set_header  X-Real-IP  $remote_addr; #加上这一行
        }
}
}
```