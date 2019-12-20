## 环境准备
1. Linux服务器一台，IP地址：192.168.80.10<br>
2. 邮件域名：mail.aa.com<br>

## 步骤
1. 关闭防火墙<br>
   `systemctl stop firewalld`

2. 安装DNS服务<br>
   `yum install bind -y`

3. `vi /etc/named.conf`，修改内容如下<br>
   ![](https://github.com/leeyoshinari/Small_Tool/blob/master/src/6eee1d96d8bfadfcbb46255528af2f24.png)<br>
   检查语法错误`named-checkconf`

4. `vi /etc/named.rfc1912.zones`，在文件末尾加入以下内容：<br>
   ![](https://github.com/leeyoshinari/Small_Tool/blob/master/src/a8af365bebc751d87c15f17f76697bec.png)<br>
   检查语法错误`named-checkconf`

5. `cd /var/named`<br>
   5.1 创建正向区域数据配置文件`cp -p named.localhost aa.com.zone`<br>
       编辑正向区域数据配置文件`vi aa.com.zone`<br>
       ![](https://github.com/leeyoshinari/Small_Tool/blob/master/src/560a15b023334f7bf4134a4c0e276e8e.png)<br>
   5.2 创建反向区域数据配置文件`cp -p named.localhost aa.com.local`<br>
       编辑反向区域数据配置文件`vi aa.com.local`<br>
       ![](https://github.com/leeyoshinari/Small_Tool/blob/master/src/f7e7328116d4d6b408b8fe7f5244fc1e.png)<br>

   检查语法错误`named-checkconf`

6. 启动DNS服务`systemctl start named`<br>
7. 设置开机启动`systemctl enable named`<br>
8. 设置服务器域名`vi /etc/resolv.conf`<br>
    `nameserver 192.168.80.10`<br>
9. 解析验证`nslookup mail.aa.com`，成功如下图：<br>
   ![](https://github.com/leeyoshinari/Small_Tool/blob/master/src/d6b312b9df75d41e6f0b71c9a6dedcd7.png)<br>
10. 验证是否支持cyrus dovecot功能`postconf –a`<br>
    ![](https://github.com/leeyoshinari/Small_Tool/blob/master/src/58574e9f510b1f935efeeba1d1fb25d3.png)<br>
   （若postfix已安装好，则会支持这两个功能，若不支持，表示postfix未安装好）<br>
11. 修改主配置文件`vi /etc/postfix/main.cf`<br>
    myhostname =mail.aa.com&nbsp;&nbsp;&nbsp;&nbsp;//主机名<br>
    mydomain = aa.com&nbsp;&nbsp;&nbsp;&nbsp;//设置本地网络的邮件域<br>
    myorigin = $mydomain&nbsp;&nbsp;&nbsp;&nbsp;//发件人的邮件域名<br>
    inet_interfaces = all&nbsp;&nbsp;&nbsp;&nbsp;//设置postfix监听的网络端口<br>
    mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain&nbsp;&nbsp;&nbsp;&nbsp;//设置可接收邮件的主机名或域名<br>
    mynetworks = 192.168.0.0/24, 127.0.0.0/8&nbsp;&nbsp;&nbsp;&nbsp;//指定了本地网络的IP段，默认只包含主机自己<br>
    relay_domains = $mydestination, outlook.com&nbsp;&nbsp;&nbsp;&nbsp;//设置可转发来自哪些域名或主机名的邮件<br>
    home_mailbox = Maildir/&nbsp;&nbsp;&nbsp;&nbsp;//邮件存储的位置<br>
12. 检查语法错误`postfix check`<br>
13. 开启服务`systenctl start postfix`<br>
14. 设置主机名及域名`vi /etc/hosts`<br>
    `192.168.80.10 mail.aa.com`
15. 创建用户账号<br>
    `useradd test`<br>
    `echo '123456' | passwd --stdin test`<br>
16. 发信测试<br>
    ```
    telnet mail.aa.com 25
    //连接成功，开始写信
    helo mail.aa.com //声明本机的主机
    mail from:jack@aa.com //声明发件人地址
    rcpt to:tom@aa.com //声明收件人地址
    data //写正文
    test send mail
    . //正文结束标记
    quit // 退出
    ```
    如果没有telnet命令，可以安装`yum install telnet -y`<br>
17. 在windows系统下，如果需要连接stmp服务器，也需要设置主机名和域名；win10系统在`C:\Windows\System32\drivers\etc`文件夹下，修改hosts文件，添加`192.168.80.10 mail.aa.com`即可。