Welcome to the adguard-libs wiki!

# Библиотека прокси Performix

* [API парсера HTTP/1 && HTTP/2](#api-%D0%BF%D0%B0%D1%80%D1%81%D0%B5%D1%80%D0%B0-http1--http2)
* [API MITM интерфейс библиотеки для перехвата SSL](#api-mitm-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D1%84%D0%B5%D0%B9%D1%81-%D0%B1%D0%B8%D0%B1%D0%BB%D0%B8%D0%BE%D1%82%D0%B5%D0%BA%D0%B8-%D0%B4%D0%BB%D1%8F-%D0%BF%D0%B5%D1%80%D0%B5%D1%85%D0%B2%D0%B0%D1%82%D0%B0-ssl)
* [Сессия прокси-сервера](#%D0%A1%D0%B5%D1%81%D1%81%D0%B8%D1%8F-%D0%BF%D1%80%D0%BE%D0%BA%D1%81%D0%B8-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B0)
  * [`ProxySession`](#proxysession)
    * [`ProxySession::ProxySession`](#proxysessionproxysession)
    * [`ProxySession::~ProxySession`](#proxysessionproxysession-1)
  * [`ProxyCallbacks`](#proxycallbacks)
    * [`ProxyCallbacks::onVSocketNeeded`](#proxycallbacksonvsocketneeded)
    * [`ProxyCallbacks::onError`](#proxycallbacksonerror)
    * [`ProxyCallbacks::onClose`](#proxycallbacksonclose)
* [Внешний API виртуального сокета](#%D0%92%D0%BD%D0%B5%D1%88%D0%BD%D0%B8%D0%B9-api-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE-%D1%81%D0%BE%D0%BA%D0%B5%D1%82%D0%B0)
  * [`FDVSocket`](#fdvsocket)
    * [`FDVSocket::FDVSocket`](#fdvsocketfdvsocket)
    * [`FDVSocket::~FDVSocket`](#fdvsocketfdvsocket-1)
  * [`FDVSocketPoller`](#fdvsocketpoller)
    * [`FDVSocketPoller::run`](#fdvsocketpollerrun)
    * [`FDVSocketPoller::start`](#fdvsocketpollerstart)
    * [`FDVSocketPoller::stop`](#fdvsocketpollerstop)
    * [`FDVSocketPoller::~FDVSocketPoller`](#fdvsocketpollerfdvsocketpoller)
* [Внутренний API виртуального сокета](#%D0%92%D0%BD%D1%83%D1%82%D1%80%D0%B5%D0%BD%D0%BD%D0%B8%D0%B9-api-%D0%B2%D0%B8%D1%80%D1%82%D1%83%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%B3%D0%BE-%D1%81%D0%BE%D0%BA%D0%B5%D1%82%D0%B0)
* [Пример использования в managed-коде](#%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%B2-managed-%D0%BA%D0%BE%D0%B4%D0%B5)

## API парсера HTTP/1 && HTTP/2

[HTTP/1/2 API](https://gist.github.com/sfionov/7ddad110328952646c22f82c97371b91)

## API MITM интерфейс библиотеки для перехвата SSL

[MITM TLS API](https://gist.github.com/sfionov/f6c95d8c08e7852ceeb6bca9e1279918)

## Сессия прокси-сервера

```c++
class ProxyCallbacks {
    virtual VSocket *onVSocketNeeded(std::string host, int port) = 0;
    virtual void onError(VSocket *socket, int error_code) = 0;
    virtual void onClose(VSocket *socket) = 0;
}

class ProxySession {

public:
   ProxySession(VSocket *clientSocket, 
                uint8_t[16] capturedRemoteHost,
                uint16_t capturedRemotePort,
                ProxyCallbacks *callbacks);
   virtual ~ProxySession();

private:
   // Client
   VSocket *clientSocket; // client's virtual socket
   uint8_t[16] capturedRemoteHost; // captured remote host (for SSL)
   uint16_t capturedRemotePort; // captured remote port (for SSL)
   ProxyCallbacks *callbacks; // callbacks for obtaining file descriptor 
                              // and informing for errors / that it is not needed anymore
   // Remote server(s)
   serverkey_t make_serverkey(uint8 server_ip[16], uint16 server_port);
   std::map<streamkey_t streamkey, VSocket *> stream_map;
};
```
### ProxySession
#### ProxySession::ProxySession
Конструктор новой прокси-сессии. На вход подаётся клиентский VirtualSocket.
```c++
ProxySession::ProxySession(VSocket *clientSocket, 
                           char[16] capturedRemoteHost,
                           uint16 capturedRemotePort,
                           ProxyCallbacks *callbacks);
```
* **`clientSocket`** - виртуальный сокет клиентского соединения
* **`capturedRemoteHost`** - перехваченный удалённый хост соединения (для логики SSL)
* **`capturedRemotePort`** - перехваченный удалённый порт соединения (для логики SSL)
* **`callbacks`** - набор коллбэков

#### ProxySession::~ProxySession()
Деструктор прокси-сессии, освобождает структуры
```c++
ProxySession::~ProxySession();
```
### ProxyCallbacks
Содержит коллбэки прокси-сессии во внешний код.
#### ProxyCallbacks::onVSocketNeeded
Вызывается в случае, если необходимо установление нового внешнего соединения (к удаленному серверу)
```c++
virtual VSocket *onVSocketNeeded(std::string host, int port);
```
* **`host`** - имя удалённого хоста
* **`port`** - номер удаленного порта
* **возвращаемое значение** - новый виртуальный сокет

#### ProxyCallbacks::onError
Вызывается в случае ошибки
```c++
virtual void onError(VSocket *socket, int error_code);
```
* **`socket`** - виртуальный сокет, на котором произошла ошибка
* **`error_code`** - код ошибки

#### ProxyCallbacks::onClose
Вызывается в случае закрытия соединения
```c++
virtual void onClose(VSocket *socket);
```
* **`socket`** - виртуальный сокет, который был закрыт и/или необходимо закрыть на стороне managed-кода

## Внешний API виртуального сокета
### C++
```c++
class VSocket {

public:
    VSocket();
    virtual ~VSocket();
};

class FDVSocket : public VSocket {

public:
    FDVSocket(int fd, FDVSocketPoller *poller); // calls poller.register(this);
    ~FDVSocket(); // calls poller.unregister(this);
}

class FDVSocketPoller {
    void run();
public:
    void start(); 
    void stop();
    FDVSocketPoller();
    ~FDVSocketPoller();
}

```
### FDVSocket
#### FDVSocket::FDVSocket()
Создаёт новый виртуальный сокет с файловым дескриптором
```c++
FDVSocket::FDVSocket(int fd, FDVSocketPoller *poller);
```
* **`fd`** - файловый дескриптор
* **`poller`** - объект поллера

#### FDVSocket::~FDVSocket()
Уничтожает виртуальный сокет.
```c++
FDVSocket::~FDVSocket();
```

### FDVSocketPoller
#### FDVSocketPoller::run
Запускает основной цикл поллинга сокетов
```c++
void FDVSocketPoller::run();
```
#### FDVSocketPoller::start
Запускает цикл run() в новом треде, если он ещё не запущен
```c++
void FDVSocketPoller::start();
```
#### FDVSocketPoller::stop
Останавливает тред поллера
```c++
void FDVSocketPoller::stop();
```
#### FDVSocketPoller::~FDVSocketPoller()
Уничтожает поллер, освобождает память
```c++
void FDVSocketPoller::~FDVSocketPoller();
```

### Пример Java API
```Java
class FDVSocketPoller implements Closeable {
    void start();
    void stop();
    void close(); // calls C++ ~FDVSocketPoller();
}

class FDVSocket implements Closeable {
    FDVSocket(FileDescriptor fd); // calls fd.attach(this); and C++ FDVPoller(); constructor
    void close(); // calls C++ ~FDVPoller();
}
```

## Внутренний API виртуального сокета
```c++
class VSocketCallbacks {
public:
    virtual void onRead(VSocket *socket, const char *data, size_t length) = 0;
    virtual void onError(VSocket *socket, int error_code) = 0;
    virtual void onClose(VSocket *socket) = 0;
}

class VSocketOutBuffer {
public:
    const char *data;
    size_t length;
    size_t position;
    VSocketOutBuffer(const char *data, size_t length);
}

struct VSocketAddress {
    uint8_t[16] ip;
    uint16_t port;
}

class VSocket {
    std::list<VSocketOutBuffer> queue;
    VSocketCallbacks callbacks;

    virtual void wantWrite(boolean flag) = 0;
public:
    void registerCallbacks(VSocketCallbacks *callbacks);
    virtual void wantRead(boolean flag) = 0;
    virtual boolean mayWrite() = 0;
    virtual void realWrite(const char *data, size_t length) = 0;

    void write(const char *data, size_t length) {
         queue.push_back(VSocketOutBuffer(data, length));
         wantWrite(true);
    }

   VSocketAddress getAddress(); // for logging and debugging
   VSocketAddress getPeerAddress(); // for logging and debugging

// Callbacks from class which processes this kind of socket
public:
    void onReadyToWrite() {
        // peek buffer from queue
        realWrite(some bytes from queue);
        // pop buffer from queue if it is fully sent
        wantWrite(/* is queue empty */);
    }

    void onRead(const char *data, size_t length) {
        callbacks->onRead(this, data, length);
    }
    void onError(int error_code) {
        callbacks->onError(this, error_code);
    }
    void onClose() {
        callbacks->onClose(this);
    }
};

class FDVSocket : public VSocket {
    int fd;
    FDVSocketPoller *poller;
public:
    FDVSocket(int fd, FDVSocketPoller *poller);
    VSocketAddress getAddress(); // use getsockname(), for example
    VSocketAddress getPeerAddress(); // use getpeername(), for example
}

class FDVSocketPoller {
private:
    std::map<int fd, FDVSocket *> map;
    int eventfd; // if we want to wakeup poller in case of registering new socket
    struct pollfd pollfds[MAX_FDS];
    int pollfdLen;

    void wakeup(); // writes to eventfd to wakeup poller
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

### VSocketCallbacks
#### VSocketCallbacks::onRead
Вызывается при чтении данных из сокета
```c++
virtual void onRead(VSocket *socket, const char *data, size_t length);
```
* **`socket`** - виртуальный сокет
* **`data`** - массив байт
* **`length`** - длина массива байт

#### VSocketCallbacks::onError
Вызывается в случае ошибки
```c++
virtual void onError(VSocket *socket, int error_code);
```
* **`socket`** - виртуальный сокет, на котором произошла ошибка
* **`error_code`** - код ошибки

#### VSocketCallbacks::onClose
Вызывается в случае закрытия соединения
```c++
virtual void onClose(VSocket *socket);
```
* **`socket`** - виртуальный сокет, который был закрыт и/или необходимо закрыть на стороне managed-кода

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