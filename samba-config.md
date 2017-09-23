删除windows缓存：
net use * /d /y

添加用户：
smbpasswd -a root 

修改用户密码：
smbpasswd -a root 
```c
简单配置：
[work]
    path = /
    guest ok = yes
    writable = yes
```
