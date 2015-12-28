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
