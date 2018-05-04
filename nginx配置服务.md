
https://blog.csdn.net/qq_17054659/article/details/77186249


[Unit] 
Description=nginx - high performance web server 
After=network.target remote-fs.target nss-lookup.target

[Service] 
Type=forking 
PIDFile=/var/run/nginx.pid 
ExecStartPre=/opt/nginx/sbin/nginx -t -c /opt/nginx/conf/nginx.conf 
ExecStart=/opt/nginx/sbin/nginx -c /opt/nginx/conf/nginx.conf 
ExecReload=/opt/nginx/sbin/nginx -s reload 
ExecStop=/opt/nginx/sbin/nginx -s stop 
ExecQuit=/opt/nginx/sbin/nginx -s quit 
PrivateTmp=true

[Install] 
WantedBy=multi-user.target


systemctl daemon-reload 
这时就可以利用systemctl进行配置了 
systemctl start/stop/reload/quit nginx.service 
若发生报错，可通过systemctl status nginx.service查看失败原因 
systemctl enable nginx.service 开机自启动