Welcome to the ser2net-example wiki!

这是一个串口和网口的透传程序。程序分为五个模块：

* seriport.c 实现串口的配置和打开。对外API： 
```c
         int open_seriport(const char *ttypath,const char* uart_speed) //ttypath：串口设备全路径，uart_speed：波特率。返回文件描述符。
```

* socket.c 实现了几个tcp服务函数:
```c
        int tcp_server(char *hname,char *sname);//建立一个tcp服务。hname:主机名或IP地址，sname：服务名或端口号，返回文件描述符。
        int tcp_wait_for_connect(int sd);//阻塞等待客户端链接。sd：tcp服务套接字描述符。

* ae.c  事件循环
利用了linux的epoll机制，实现的比较简单，只能注册文件描述符读事件，事件函数共享，事件函数需要一个文件描述符参数，用来接收数据。

```c
        int ae_init(void (*cb)(int)); //模块初始化，事件函数注册。
        int ae_add_event(int fd,int mask);//向事件循环注册一个文件描述符
        int ae_delete_event(int fd);//在事件循环删除一个文件描述符。
        int ae_loop();  //事件循环。

```     
