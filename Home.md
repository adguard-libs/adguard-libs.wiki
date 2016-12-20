Welcome to the adguard-libs wiki!

#Библиотека прокси Performix

## Архитектура без MITM

![Architecture](https://github.com/adguard-libs/adguard-libs/blob/master/Architecture%20of%20the%20LIB%20(without%20MITM%20TLS).png)


## API Парзера HTTP/1 && HTTP/2

[HTTP/1/2 API](https://gist.github.com/sfionov/7ddad110328952646c22f82c97371b91)

## API MITM Интерфейс библиотеки для перехвата SSL

[MITM TLS API](https://gist.github.com/sfionov/f6c95d8c08e7852ceeb6bca9e1279918)

##Структура контекста сессии

```c++
Class VSession() {

public:
   VSession();
   virtual ~VSession();

private:
   // Client
   int clfd; // client's physical socket fd
   uchar clip[4]; // client's IP4 address
   uint16 clport; // client's port
   // Server(s) and streams
   typedef streamkey_t uint128;
   streamkey_t make_streamkey(uint8 ip[4], uint16 port, int32 streamid, uint8 clip[4], uint16 clport);
   std::map<streamkey_t streamkey, int fd> stream_map;
   ..
};
```
## Внешний API виртуального сокета
```c++
Class VSocket {

public:
   // Конструктор-деструктор
   VSocket(int fd);
   virtual ~VSocket();

};
```


## Внутренний API виртуального сокета

```c++
Class VSocket {

private:

};
```
