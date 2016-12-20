Welcome to the adguard-libs wiki!

# Библиотека прокси Performix

* [API парсера HTTP/1 && HTTP/2](#api-%D0%BF%D0%B0%D1%80%D1%81%D0%B5%D1%80%D0%B0-http1--http2)
* [API MITM интерфейс библиотеки для перехвата SSL](#api-mitm-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-%D0%B1%D0%B8%D0%B1%D0%BB%D0%B8%D0%BE%D1%82%D0%B5%D0%BA%D0%B8-%D0%B4%D0%BB%D1%8F-%D0%BF%D0%B5%D1%80%D0%B5%D1%85%D0%B2%D0%B0%D1%82%D0%B0-ssl)
* [Структура контекста сессии](#%D0%A1%D1%82%D1%80%D1%83%D0%BA%D1%82%D1%83%D1%80%D0%B0-%D0%BA%D0%BE%D0%BD%D1%82%D0%B5%D0%BA%D1%81%D1%82%D0%B0-%D1%81%D0%B5%D1%81%D1%81%D0%B8%D0%B8)
* [Внешний API виртуального сокета](#%D0%92%D0%BD%D0%B5%D1%88%D0%BD%D0%B8%D0%B9-api-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE-%D1%81%D0%BE%D0%BA%D0%B5%D1%82%D0%B0)
* [Внутренний API виртуального сокета](#%D0%92%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%B9-api-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE-%D1%81%D0%BE%D0%BA%D0%B5%D1%82%D0%B0)
* [Пример использования в managed-коде](#%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%B2-managed-%D0%BA%D0%BE%D0%B4%D0%B5)

## API парсера HTTP/1 && HTTP/2

[HTTP/1/2 API](https://gist.github.com/sfionov/7ddad110328952646c22f82c97371b91)

## API MITM интерфейс библиотеки для перехвата SSL

[MITM TLS API](https://gist.github.com/sfionov/f6c95d8c08e7852ceeb6bca9e1279918)

## Структура контекста сессии

```c++
class ProxyCallbacks {
    VSocket *onVSocketNeeded(std::string host, int port);
    onError(VSocket *socket, int error_code);
    onClose(VSocket *socket);
}

class ProxySession {

public:
   ProxySession(VSocket *clientSocket, 
                char[16] capturedRemoteHost,
                uint16 capturedRemotePort,
                ProxyCallbacks *callbacks);
   virtual ~ProxySession();

private:
   // Client
   VSocket *clientSocket; // client's virtual socket
   char[16] capturedRemoteHost; // captured remote host (for SSL)
   uint16 capturedRemotePort; // captured remote port (for SSL)
   ProxyCallbacks *callbacks; // callbacks for obtaining file descriptor 
                              // and informing for errors / that it is not needed anymore
   // Remote server(s)
   serverkey_t make_serverkey(uint8 server_ip[16], uint16 server_port);
   std::map<streamkey_t streamkey, VSocket *> stream_map;
};
```
## Внешний API виртуального сокета
### C++
```c++
class VSocket {

public:
   // Конструктор-деструктор
   VSocket();
   virtual ~VSocket();

};

class FDVSocket {
    int fd;
    FDVSocketPoller *poller;
public:
    FDVSocket(int fd, FDVSocketPoller *poller); // calls poller.register(this);
    ~FDVSocket(); // calls poller.unregister(this);
}
```
### Java
```Java
class FDVSocket implements Closeable {
    FDVSocket(FileDescriptor fd); // calls fd.attach(this); and C++ FDVPoller(); constructor
    void close(); // calls C++ ~FDVPoller();
}
```

## Внутренний API виртуального сокета

```c++

typedef void (*OnReadHandler)(void *attachment, const char *data, size_t length);

class VSocket {
    std::list<std::pair<const char *buffer, size_t length>> queue;
private:
    void onReadyToWrite();
    OnReadHandler onReadHandler;
    void *attachment;
public:
    void registerOnReadHandler(void *this_ptr, OnReadHandler method_ptr);
    void onRead(const char *data, size_t length) {
        onReadHandler(attachment, data, length);
    }
    virtual void wantRead(boolean flag) = 0;
    virtual boolean mayWrite() = 0;
    void write(const char *data, size_t length) {
         queue.push_back(std::pair<const char *, size_t>(data, length));
    }
   ... getAddress(); // for logging and debugging
   ... getPeerAddress(); // for logging and debugging
};

class FDVSocket {
    int fd;
public:
    FDVSocket(int fd, FDVSocketPoller *poller);
    ... getAddress(); // use getsockname(), for example
    ... getPeerAddress(); // use getpeername(), for example
}

class FDVSocketPoller {
private:
    std::map<int fd, FDVSocket *> map;
    struct pollfd[MAX_FDS];
    pollfd_len;
public:
    void run();
    void registerSocket(FDVSocket *socket);
    void unregisterSocket(FDVSocket *socket);
}
```
Java
```java
class FDVSocketPoller {
    void start();
}
```


## Пример использования в managed-коде
```java
FDVSocketPoller poller;
poller.start();

...
SocketChannel ch = serverSocketChannel.accept();
ch.setNonBlocking(true);

ProxySession session = new ProxySession(((FileDescriptorChannel) ch).getFD(), null, 0,
    new ProxyCallbacks() {
        VSocket onVSocketNeeded();
        void onError(VSocket socket, int errorCode);
        void onClose(VSocket socket) {
            ((FDVSocket) socket).getFD().close();
            if (socket.getFD() == ((FileDescriptorChannel) ch).getFD()) {
                session.close();
                sessions.remove(session);
            }
        }
    });
sessions.add(session);
```