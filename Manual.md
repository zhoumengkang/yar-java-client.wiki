PHP服务器端
---
提供了两个 rpc api ，模拟的业务场景是点赞赠送金币和发布帖子赠送金币。

```php
<?php
 
class RewardScoreService {
    /**
     * $uid 给 $fid 点赞
     * @param $fid  interge
     * @param $uid  interge
     * @return void
     */
    public function support($uid,$fid){
        return "support:uid:$uid:fid:$fid";
    }
 
    /**
     * $uid 发布了帖子 $fid 
     * @param $fid  interge
     * @param $uid  interge
     * @return void
     */
    public function post($uid,$fid){
        return "post:uid:$uid:fid:$fid";
    }
}
 
$yar_server = new Yar_server(new RewardScoreService());
$yar_server->handle();
```

http://mengkang.net/demo/yar-server/RewardScoreService.php 已实现上面的代码，可以直接访问，用于测试。

# Java 服务器端

同步调用
---
在同步调用时，需要先定义一个远程服务器上的 rpc api 的接口，然后 yar java client 内部使用**动态代理**的方式实现对该接口的调用。

```java
/**
 * 定义 rpc 接口
 */
public interface RewardScoreService{
    String support(int uid,int fid);
    String post(int uid,int fid);
}
```

然后通过如下方式实现调用

```java
YarClient yarClient  = new YarClient("http://mengkang.net/demo/yar-server/RewardScoreService.php");
RewardScoreService rewardScoreService = (RewardScoreService) yarClient.useService(RewardScoreService.class);
rewardScoreService.support(1, 2);
```

如果需要配置一些参数，则可通过`YarClientOptions`来配置
```java
YarClientOptions yarClientOptions = new YarClientOptions();

yarClientOptions.setConnect_timeout(2000);
YarClient yarClient  = new YarClient("http://mengkang.net/demo/yar-server/RewardScoreService.php",yarClientOptions);

RewardScoreService rewardScoreService = (RewardScoreService) yarClient.useService(RewardScoreService.class);
rewardScoreService.post(1, 20);
```

异步并发调用
---

并发调用的 api 均按照 php c 扩展版本的 yar 协议为准 原版 api http://php.net/manual/zh/class.yar-concurrent-client.php

`YarConcurrentClient.call`方法注册，

`YarConcurrentClient.loop`并行调用，

`YarConcurrentClient.reset`清空任务。

回调函数需要继承实现`YarConcurrentCallback`里面定义了两个方法：`async`是针对并行调用发出之后立即执行的任务，而`success`则是每个请求之后返回的结果。

而对 php 多参数的，我使用了一个`YarConcurrentTask`来取代，通过下面的实例即可知道如何使用

```java
public class YarConcurrentClientTest extends TestCase {

    /**
     * rpc api 地址
     */
    static String uri = "http://mengkang.net/demo/yar-server/RewardScoreService.php";

    public class callback extends YarConcurrentCallback {

        public void async() {
            System.out.println("现在, 所有的请求都发出去了, 还没有任何请求返回");
        }

        public Object success() {
            return retValue;
        }

    }

    public class errorCallback extends YarConcurrentErrorCallback {
        @Override
        void error() {
            System.out.println("出错了");
        }
    }

    public void testLoop() throws Exception {

        String packagerName = YarConfig.getString("yar.packager");
        YarClientOptions yarClientOptions = new YarClientOptions();
        yarClientOptions.setConnect_timeout(2000);

        // 第一种调用方式
        YarConcurrentClient.call(new YarConcurrentTask(uri, "support", new Object[]{1, 2}, packagerName, new callback()));
        
        // 第二种调用方式 增加一些额外配置选项
        YarConcurrentClient.call(new YarConcurrentTask(uri, "support", new Object[]{1, 2}, packagerName, new callback(),yarClientOptions));

        // 第三种调用方式 有正确的回调和错误的回调
        YarConcurrentClient.call(new YarConcurrentTask(uri,"post",new Object[]{1,2},packagerName,new callback(),new errorCallback()));
        
        // 第四种调用方式 在第三种的基础上增加额外的配置选项
        YarConcurrentClient.call(new YarConcurrentTask(uri,"post",new Object[]{1,2},packagerName,new callback(),new errorCallback(),yarClientOptions));

        YarConcurrentClient.loop(new callback());
        YarConcurrentClient.reset();
    }
}
```