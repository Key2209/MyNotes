# Begin

## 快捷键

- `alt +enter` // 自动创建类的定义
- `F1` // 查看帮助，文档
- `F2` // 快速到变量声明
- `Shift + F2` // 函数的声明和定义之间快速切换
- `F4` // 在 cpp 和 h 文件切换
- `shift + F4` // 在 cpp 和 h 文件切换
- `Ctrl + M` 创建书签， `Ctrl + .` 切换书签 `Alt + M`打开书签栏。
- `Ctrl + Enter` 换行 ， `Ctrl +Shift + Enter` 到上一行添加
- `Ctrl + ]`,`Ctrl+[` 跳到程序段结尾 或者开头
- `Ctrl + I` 自动缩进当前行
- `Shift+delete` 剪切当前行，可以当做删除用
- `Ctrl + R` 运行程序
- `Ctrl + B` Build 项目
- `Ctrl + /` 注释当前行 或者选中的区域

## 布局

水平，垂直，栅格Grid

分裂器：用户可手动调整

# C++语法

## 类与继承

```c++
class MyComboBox : public QComboBox//共有继承,将父类的public,protect继承为MyComboBox的public变量
{
    
public:
    MyComboBox(QWidget *parent);
    
protected:
    void mousePressEvent(QMouseEvent* event) override;//"override":确保这个函数确实是继承自基类 (QComboBox) 的虚函数
    
};
```



# Socket网络编程

## 原理

Socket为计网中应用层和运输层中间的抽象接口，可以相当于一个库，免去写更底层的方面

在使用Socket进行通信时，一个程序作为客户端，另一个程序作为服务器端，它们通过创建和使用套接字进行数据传输。

![image-20251019151440446](C:\Users\22092\AppData\Roaming\Typora\typora-user-images\image-20251019151440446.png)

## 接口函数

### Server

#### 笔记

1. 在构造函数中实例化server，监听新连接的信号

   ```c++
   server=new QTcpServer();//实例化TcpServer
   connect(server,SIGNAL(newConnection()),this,SLOT(newClient_connect()));
   ```

2. 连接客户端，获得对应socket

   ```c++
   void Widget::newClient_connect()
   {
       if(server->hasPendingConnections())
       {
           QTcpSocket *connection=server->nextPendingConnection();//获得发送发送连接信号的socket
           qDebug()<<"client Adr:"<<connection->peerAddress().toIPv4Address()<<"port:"<<connection->peerPort();
           ui->textEdit_recv->insertPlainText("客户端ip地址:"+connection->peerAddress().toString()
                                              +"\n端口:"+QString::number(connection->peerPort())+"\n" );
           connect(connection,SIGNAL(readyRead()),this,SLOT(readyRead_handler()));
           connect(connection,SIGNAL(disconnected()),this,SLOT(misConnected()));
           connect(connection,SIGNAL(stateChanged(QAbstractSocket::SocketState)),this,SLOT(stateChanged(QAbstractSocket::SocketState)));
       }
   }
   ```

3. 常用API

   ```c++
   //1.
   QTcpSocket *tmpSock=qobject_cast<QTcpSocket *>(sender());//sender():返回当前触发信号的 对象指针
   
   //2.获取server下的所有socket，发送信息
   QList<QTcpSocket*> socketClients=server->findChildren<QTcpSocket*>();
       if(ui->comboBox_children->currentText()=="All")
       {
           for(QTcpSocket* temp :std::as_const(socketClients))//遍历socket
           {
               temp->write(ui->textEdit_send->toPlainText().toStdString().c_str());
           }
       }
       else
       {
           if(childIndex>=socketClients.length()||childIndex<0)return;
           socketClients[childIndex]->write(ui->textEdit_send->toPlainText().toStdString().c_str());
       }
   
   
   //3.断开连接
       QList<QTcpSocket*> tcpsocketclients=server->findChildren<QTcpSocket*>();
       for(QTcpSocket* temp:std::as_const(tcpsocketclients))
       {
           temp->close();
       }
       server->close();
   
   
   //4.读取客户端信息
   void Widget::readyRead_handler()
   {
       QTcpSocket *tmpSock=qobject_cast<QTcpSocket *>(sender());
       qDebug()<<"Received:";
       QByteArray receiveData=tmpSock->readAll();
       ui->textEdit_recv->insertPlainText("客户端: "+receiveData+"\n");
   }
   
   ```

   

   

#### 备忘录

##### 核心类



| 类名                         | 模块        | 功能概述                                          |
| ---------------------------- | ----------- | ------------------------------------------------- |
| **QTcpServer**               | `QtNetwork` | 服务器端监听端口、接受客户端连接。                |
| **QTcpSocket**               | `QtNetwork` | 表示一个 TCP 连接，负责数据收发。                 |
| **QAbstractSocket**          | `QtNetwork` | `QTcpSocket` 的基类，定义通用状态、错误、信号等。 |
| **QHostAddress**             | `QtNetwork` | 封装 IP 地址（IPv4 / IPv6）。                     |
| **QNetworkInterface**        | `QtNetwork` | 获取本机网卡、IP 地址信息。                       |
| **QDataStream / QByteArray** | `QtCore`    | 数据序列化与传输封装。                            |



##### 服务器端(`QTcpServer`) 常用接口

| 函数                                                     | 说明                         |
| -------------------------------------------------------- | ---------------------------- |
| `bool listen(const QHostAddress &address, quint16 port)` | 开始监听指定 IP 与端口。     |
| `void close()`                                           | 停止监听。                   |
| `bool hasPendingConnections()`                           | 是否有等待处理的客户端连接。 |
| `QTcpSocket *nextPendingConnection()`                    | 获取下一个客户端连接套接字。 |
| `bool isListening()`                                     | 是否处于监听状态。           |
| `QHostAddress serverAddress()`                           | 获取当前监听 IP 地址。       |
| `quint16 serverPort()`                                   | 获取当前监听端口号。         |

##### 信号

| 信号                                                         | 说明                       |
| ------------------------------------------------------------ | -------------------------- |
| `void newConnection()`                                       | 当有新的客户端连接时触发。 |
| `void acceptError(QAbstractSocket::SocketError socketError)` | 接收连接时出错触发。       |

##### QAbstractSocket 状态枚举

| 枚举值             | 含义                           |
| ------------------ | ------------------------------ |
| `UnconnectedState` | 没有连接。                     |
| `HostLookupState`  | 正在进行主机地址查找。         |
| `ConnectingState`  | 正在尝试连接。                 |
| `ConnectedState`   | 已连接。                       |
| `BoundState`       | 已绑定到地址（服务端监听时）。 |
| `ClosingState`     | 关闭中。                       |







# 遇到的问题

#### QWidget 默认绘制介入（背景填充问题）



如果 QSS 设置了 `background-color`，但仍然不生效，很可能是 Qt 的样式引擎 (`QStyle`) 在绘制默认的 `QWidget` 背景。

- **问题：** 默认情况下，`QWidget` 可能会根据系统主题自动填充背景，覆盖 QSS 设置。

- **排查方法：强制 QSS 绘制** 在你的 **`topWidget` 的构造函数** 中，确保启用了样式表绘制：

  C++

  ```
  // topWidget.cpp 构造函数
  topWidget::topWidget(QWidget *parent) : QWidget(parent)
  {
      // ...
      // 告诉 Qt：这个控件的背景完全由样式表控制
      this->setAttribute(Qt::WA_StyledBackground, true); 
      // ...
  }
  ```

#### 引用，const警告

QString &name	使用引用,避免复制,减小开销,const防止修改

```c++
    this->setMouseTracking(true);//时刻追踪鼠标,时刻触发mousemoveevent,不然鼠标触控到控件不会追踪(moveEvent)
    for (QWidget* &child : findChildren<QWidget*>()) {
        child->setMouseTracking(true);
    }
    
    
    //初始化喜欢,最近播放,本地和下载界面
    QVector<QString> musicWidgetName={"like","history","download"};
    for(const QString &name:musicWidgetName)
    {
        music_widget* musicWidget=new music_widget;
        musicWidget->setPlaylistName(name);//设置歌单名字
        musicWidget->setObjectName(name);
        ui->stackedWidget_music->addWidget(musicWidget);
        qDebug()<<musicWidget; 
    }
```







# 备忘录

