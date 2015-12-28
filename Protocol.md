# Yar Header
yar_header c 原版
---
```c
#ifdef PHP_WIN32
#pragma pack(push)
#pragma pack(1)
#endif
typedef struct _yar_header {
    unsigned int   id;            // transaction id
    unsigned short version;       // protocl version
    unsigned int   magic_num;     // default is: 0x80DFEC60
    unsigned int   reserved;
    unsigned char  provider[32];  // reqeust from who
    unsigned char  token[32];     // request token, used for authentication
    unsigned int   body_len;      // request body len
}
#ifndef PHP_WIN32
__attribute__ ((packed))
#endif
yar_header_t;
#ifdef PHP_WIN32
#pragma pack(pop)
#endif
```

yar header 是一字节对齐的，这样使得原本84字节的大小的结构体只需要82个字节来容纳，同时也使得不管什么语言在写入二进制流的时候都比较方便。

![](http://mengkang.net/upload/image/2015/1212/1449906349384302.png)

在`yar`中规定的传输协议如下图所示，请求体为82个字节的`yar_header_t`和8字节的打包名称和请求实体`yar_request_t`，在`yar_header_t`里面用`body_len`记录8字节的打包名称+请求实体的长度；返回体类似，只是实体内容的结构体稍微不同，在`reval`里面才是实际最后客户端需要的结果。

整个传输以二进制流的形式传送。

YarHeader Java bean
---

```java
public class YarHeader {
    private int id;
    private short version;
    private int magicNum;
    private int reserved;
    private String provider;
    private String token;
    private int bodyLen;

    // get and set ...
}
```