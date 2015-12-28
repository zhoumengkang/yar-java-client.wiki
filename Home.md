# Yar 传输协议
在`yar`中规定的传输协议如下图所示，请求体为82个字节的`yar_header_t`和8字节的打包名称和请求实体`yar_request_t`，在`yar_header_t`里面用`body_len`记录8字节的打包名称+请求实体的长度；返回体类似，只是实体内容的结构体稍微不同，在`reval`里面才是实际最后客户端需要的结果。
整个传输以二进制流的形式传送。
![](http://mengkang.net/upload/image/2015/1212/1449906349384302.png)