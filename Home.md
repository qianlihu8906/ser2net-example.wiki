Welcome to the ser2net-example wiki!

这是一个串口和网口的透传程序。程序分为五个模块：

* seriport.c 实现串口的配置和打开。对外API： 
```c
         int open_seriport(const char *ttypath,const char* uart_speed) //
```

* socket.c 实现了几个tcp服务框架函数:
```c
        int tcp_server(char *hname,char *sname);
        int tcp_wait_for_connect(int sd);

```        
