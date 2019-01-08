# 实时音视频通信（RTC）和低延时直播调研

## 1. 现状及概念介绍

> 这次调研的数据很多都是一线最新的数据，是各大云厂商及大客户正在做、准备做或者已经完成的的项目，各大公司架构设计部分尽可能给大家展示各个公司最新的架构，但是由于资料有限，数据更新不及时，可能会有偏差。


- **低延时直播:** 短延時直播仍然是直播业务类型, 只是延时比较低, 短延時直播的业务类型相对简单, 数据单向传输，一個主播推流，参与的播放者人数沒有限制，**上百萬** 都可以。
- **实时音视频通信:** 使用WebRTC主要用於解決实时音视频的需求，必然对延遲要求非常嚴格, 一個會議室中参与的多方可以進行視頻通話, 每個参与者可以看到其他参与者，也能听到其他参与者説話。每個参与者既有推流，又有播放，数据是双向的。所以参与人数不會太多，一般不能超过20個，时延要求在400ms - 800ms。

<img src="rtc/rtc_vs_low.png" width = "90%" height = "90%" alt="高可用架构图" />


- 视频延迟和人感官的关系，如下表所示：通信过程中最好将视频延迟控制在800毫秒以内

| 延时 |   感官描述     |  
| :--: | :-------: |
| 0 ~ 400毫秒 | 人感觉不到视频在通信过程中的延迟 |
| 400 ~ 800毫秒 | 人能感觉到轻微延迟，但不影响通信互动 |
| 800毫秒以上 | 人能感觉到延迟而且影响通信互动|


### 1.1 阿里云

- 实时通信方案

<img src="rtc/ali_rtc.png" width = "90%" height = "90%" alt="实时通信方案" />

- 淘宝直播技术架构

<img src="rtc/ali_taobao.png" width = "90%" height = "90%" alt="淘宝直播技术架构" />

- **ARTP**的收益

<img src="rtc/earnings_report.png" width = "90%" height = "90%" alt="ARTP的收益" />

- **AliQUIC** --- 阿里云的传输网络解决方案

<img src="rtc/ali_quic.png" width = "60%" height = "80%" alt="ARTP的收益" />

特点：

> 阿里云的传输网络AliQUIC不是一个协议, 而是一种CDN last mile和middle mile的网络传输解决方案。在这个网络方案里，AliQUIC不仅仅针对Web类应用，而是扩展到游戏，实时音视频通信，互动直播和IM弹幕等一系列的场景，针对不同的场景，使用不同的算法和技术。

> 阿里云传输网络AliQUIC解决方案，在Web类应用、游戏、实时音视频通信、互动直播和IM弹幕等一系列场景下，可以采用不同的拥塞算法、流控技术、多路径传输以及流复用规则等，场景化的解决问题。同时，AliQUIC也具备模块化、扁平化和软硬一体化的特点，可以被很方便的调用，与业务打通。在单机性能上也得到提升。

### 1.2 腾讯云

- 小程序的RTC

<img src="rtc/qq_xiaochengxu.png" width = "60%" height = "80%" alt="小程序的RTC vs Webrtc" />

下图所展示的就是腾讯视频云在小程序音视频和WebRTC互通问题上所采取的方案

<img src="rtc/qq_rtmp_to_rtc.png" width = "60%" height = "80%" alt="小程序的RTC vs Webrtc" />


1. 首先，微信端的小程序通过腾讯视频云SDK将音视频流推送到腾讯云 RTMP 服务器。

2. 其次，腾讯云 RTMP 服务器的会对音视频数据进行初步的转化处理，然后透传给腾讯视频云的实时音视频后台集群。

3. 再次，实时音视频后台会再次将数据交给一个叫做 WebRTC-Proxy 的模块，就在这里， WebRTC-Proxy 要将来自小程序音视频的音视频数据翻译成 WebRTC 理解的“语言”。

4. 最后，在PC上的Chrome浏览器，就可以通过浏览器内置的WebRTC模块跟 WebRTC-Proxy 通讯，进而看到小程序端的视频影像。

5. 上面的四个过程倒过来，就可以实现双向视频通话；而将腾讯视频云作为星型结构的中心节点，多个端（不管是小程序还是Chrome浏览器）都接入进来，那就可以形成多人音视频解决方案。


- quic
	
	腾讯安全云网关 (STGW) 和腾讯云负载均衡器（Cloud Load Balance）在 2017 年 7 月份就已经在服务端上支持了 Quic 协议。
	
- Tencent-RTC
	
	腾讯云Tencent-RTC全球端到端平均延迟已实现小于100ms，同时抗丢包率大于40%，抗网络抖动大于1000ms。

### 1.3 声网

<img src="rtc/agora_arc.png" width = "80%" height = "100%" alt="YY架构" />

### 1.4 YY

<img src="rtc/yy_arc.png" width = "80%" height = "100%" alt="YY架构" />

- **媒体前端** 可以理解为CDN边缘服务器，Relay中继器可以理解为源站，并且采用的是**中心调度（MSessMgr）**的方式。

<img src="rtc/yy_client.png" width = "80%" height = "100%" alt="YY架构" />

- 这个是一个UDP推流 + UDP拉流的一个流程图。

### 1.5 三体云 && 陌陌

- kcp -> rtp/rtcp（自研）

- 腾讯sdk（quic封装的私有的传输协议）

### 1.6 百家云 && 跟谁学

- **rtp/rtcp (自研) + licode**

<img src="rtc/genshuixue_arc.png" width = "80%" height = "80%" alt="教育行业的直播架构" />

### 1.7 头条

- webrtc的解决方案

### 1.8 快手(KTP)

- 快手多媒体传输协议KTP（Kwai Transport Protocol，快手传输协议）

<img src="rtc/gifshow_arc.png" width = "80%" height = "100%" alt="YY架构" />

> 据介绍: 涵盖网络状态估计、网络传输控制、信源信道联合优化等多个维度，支持动态码率自适应、帧率自适应、混合FEC/ARQ、非对称差错保护。

> 目前，KTP已全面服务于快手的业务，在性能方面，**短视频上传** 可以达到抗90%丢包，上传失败率相比传统TCP降低27%，取消率降低23%；在直播连麦时，延迟低于400ms，并且对20%丢包做到无感知；在 **直播推流场景** 下，当网络丢包率为零时，KTP直播推流的带宽利用率比TCP推流提升约25%，随着丢包率增大，KTP相对TCP的增益越明显，当网络丢包率增大到20%时，KTP直播推流的带宽利用率达到TCP推流的六倍。此外，KTP还支持多路复用，可以做到无感知网络切换，比如用户在WIFI和4G间互相切换时，网络也不会中断。

### 1.9 即构科技

<img src="rtc/zego_before.png" width = "80%" height = "100%" alt="zego_before" />

> 由于RTMP的实时性并不是很好，在浏览器端没有办法通过RTMP进行上行传输达到低延时的特点，所以即构对原有的系统架构进行了升级，在低延时的实时传输网络中加入了WebRTC网关服务器，具体如下图所示。

<img src="rtc/zego_after.png" width = "80%" height = "100%" alt="zego_after" />

> 在加入了WebRTC网关服务器后（图中红线部分所示），即构的系统已经能全面支持网页端视频互动场景，同时实现了APP、微信小程序、WebRTC三端的连麦互通。浏览器登录 https://videotalk.zego.im/ 即可体验 Web版 demo。

<img src="rtc/zego_arc.png" width = "80%" height = "100%" alt="zego_arc" />

> 首先我们需要了解网关在架构中的地位。如上图，左边是浏览器端的接入方式，右上角是后台房间、信令等服务，中间就是Gateway。通过网关可以连接即构现有的实时音视频架构，而即构的架构是基于UDP私有协议的，同时搭配CDN分发网络，或者是自主实现的RDN服务器。同时即构的架构体系中还包含了部署在全球范围的实时音视频架构。通过网关与原有的媒体服务器进行连接，可以轻易实现跨国实时音视频通信。目前，即构的架构体系在路由器选择和负载平衡方面都非常完善，只需要在中间的Gateway中进行对接就能获得原本架构中的实时音视频能力。

<img src="rtc/zego_rtp_rtmp.png" width = "80%" height = "100%" alt="zego_arc" />

## 2. 开源项目

<img src="rtc/opensource_all.jpg" width = "80%" height = "100%" alt="开源项目汇总" />

[Kurento](http://www.kurento.org/)

有JS / Node /和Java的SDK。 开发人员可以使用SDK操作Kurento。有使用Node.js（Kurento + WebRTC + Node.js）管理Kurento媒体服务器非常详细的文档和代码。 目前，它也可以作为SFU模式。

[Janus](https://janus.conf.meetecho.com/docs/janus__videoroom_8c.html)

Janus出发点是网关，它的开发商是Meetecho公司，Slack推出的视频通话方案就是基于这个开源系统的。Janus是由Meetecho开发的一个开源WebRTC媒体网关。不论是做流媒体、视频会议、录制、网关，都可以基于Janus来实现。
	
Janus核心是WebRTC的“gateway”，它是用C语言实现并且是在libsrtp和libnice之上开发的（实现SRTP和ICE协议也被Google和mozilla使用）。 通过添加各种插件，可以实现不同的功能或用例，例如SFU。 正如我在前一篇文章中所写的，它已经在Slack中使用了。 许可证最初是AGPL，但是在Alex和Oleg（CoTurn的创建者）讨论后，更改为GPLv3。

[Jitsi VideoBridge](https://jitsi.org/jitsi-videobridge/)

Jitsi只是实现了SFU模型，不包含MCU，由于功能单一，只是一个转化路由，所以这个系统是列表中是较为稳定的一个开源系统。如果只是需要实现简单的转发功能，这个开源系统是不错的选择。

[Licode](http://lynckia.com/licode/index.html)

具有SFU和MCU功能，它的架构是插件式的，也就是说，如果你想在自己的源代码上附加某些功能，可以直接使用Licode对自己的系统进行补充，既能保留原有系统的特性，又能达到完善功能的目的。

[Intel Collaboration Suite for WebRTC](https://software.intel.com/en-us/webrtc-sdk)

Intel使用Licode实现了一个Intel CS for WebRTC的套件，它是免费的，有提供Client端和Server端的SDK，但是这个系统不开源。我们在一些沙龙活动中会经常看到有关这个系统的介绍，基于这个系统配合使用Intel方案也是不错的选择。这个系统也是列表中唯一支持RTMP转协议的系统。

[MediaSoup](http://link.zhihu.com/?target=http%3A//mediasoup.org/)

这个系统只支持SFU，核心是用C语言（使用例如libuv）实现的, 其余的开发语言是Node.js。对于熟悉Node.js语言的开发人员来说，这个开源系统比较容易学习。

## 3. 技术点

### 3.1 丢包处理方案

- **FEC** ：可以分为两大类：基于信源和基于信道。信源FEC是，包可以多发几遍，对于音频来说一秒可以发50个包，信源FEC就发两倍100个包，同样大小多发一遍，来实现抗丢包。基于信道的抗丢包是，比如当前的丢包率25%，我们可以加50%的抗丢包。那么原始有4个包，经过处理生成6个包，这6个包到达任意的4个包，都可以实现准确解码。

- **PLC：** 是一个完全后端的抗丢包方法，有最简单的插值法、过采样法、还有WebRTC比较流行的拉伸和缩短法。WebRTC的这种方法效果不是很好，因为拉长或缩短会改变声音的频率，会产生奇怪的声音，或者改变语速。插值法采用的策略是，第一个包到了，第二个包丢了，第三个包到了，可以通过差值来实现。一般的PLC，可以对抗5%的丢包，再高了就效果不好。

- **ARC：** 自动码率控制。 ARC是一种针对当前网络状态进行估计，并且回传回来主动进行码率调整的策略。

- **ARQ：** 自动请求重传。当网络延时比较低的时候，我们可以通过重传的方法来实现抗丢包。这种方案有两种策略：第一种，发出一个包，只要在规定的时间没有响应，就再发一个包；第二种，发出一个包会等它的请求，如果它的请求到了就给它一个重传包。但是这种技术的使用前提是端到端的网络延时比较短，如果延时比较长，比如延时200-400毫秒，用重传请求的方法，网络传输的延时会更长。

### 3.2 拥塞控制算法

> WebRTC拥塞控制有两部分：基于延迟的拥塞控制和基于丢包的拥塞控制，它是一个尽力而为的拥塞控制算法，牺牲了拥塞控制的公平性换取尽量大的吞吐量

- 基于延迟的拥塞控制
	- 包组与延迟
	- 滤波器
	- 过载检测
	- AIMD码率调节（Additive Increase Multiplicative Decrease, 和式增加，积式减少）

- 基于丢包的拥塞控制
 	- 当 2% < 丢包率 < 10%,维持当前的码率值
当 丢包率 >= 10%, 按丢包率进行当前码率递减，等到新的码率值

### 3.3 pacer

> 在estimator根据网络状态决策出新的通信码率（target bitrate），它会将这个码率设置到pacer当中，要求pacer按照新的码率来计算发包频率。因为在视频通信中，单帧视频可能有上百KB,如果是当视频帧被编码器编码出来后，就立即进行RTP打包发送，瞬时会发送大量的数据到网络上，可能会引起网络衰减和通信恶化。WebRTC引入pacer，pacer会根据estimator评估出来的码率，按照最小单位时间（5ms）做时间分片进行递进发送数据，避免瞬时对网络的冲击。pacer的目的就是让视频数据按照评估码率均匀的分布在各个时间片里发送， 所以在弱网的WiFi环境，pacer是个非常重要的关键步骤

<img src="rtc/pacer.jpeg" width = "100%" height = "100%" alt="pcaer" />

## 4. 资料参考

1. [WebRTC 开发工具](http://webrtc.org.cn/link/)
2. [【双11】阿里云边缘节点ENS助力淘宝构建音视频通信网络](https://yq.aliyun.com/articles/669260)
3. [阿里雲李剛：下一代低延時的直播CDN](https://hk.saowen.com/a/bb2684294d40e4a70731e97ffb26d2e223983aec977064e7e2da4551a2cd5bcd)
4. [阿里云AliQUIC：非协议的网络传输解决方案](https://www.asiaott.com/2018/10/17-168509.html)
5. [「杭州云栖」AliQUIC：场景化高性能传输网络实践](https://news.baidu.com/share/detail/9740807787940612208)
6. [打通小程序音视频和webRTC](https://cloud.tencent.com/developer/article/1115258)
7. [声网的WebRTC服务架构与实践]()
8. [网易工业级WebRTC应用实践深度解析](http://www.ctiforum.com/news/guandian/539631.html)
9. [面向不可靠网络的全新抗丢包编解码器框架声网Agora.io](https://zhuanlan.zhihu.com/p/30461650)
10. [WebRTC::FEC](https://www.cnblogs.com/webrtc/p/7402570.html)
11. [快手科技音视频技术亮相ChinaMM，首次公开多媒体传输协议KTP](https://www.jiqizhixin.com/articles/092003)
12. [基于Licode的WebRTC全球分布式架构]()
13. [RTC在⼤大规模直播场景下的技术分析]()
14. [即构自研Webrtc网关服务器架构实践](https://www.zego.im/article/2018/07/23/%E5%8D%B3%E6%9E%84%E8%87%AA%E7%A0%94webrtc%E7%BD%91%E5%85%B3%E6%9C%8D%E5%8A%A1%E5%99%A8%E6%9E%B6%E6%9E%84%E5%AE%9E%E8%B7%B5/)
15. [WebRTC网关服务器搭建：开源技术 vs 自行研发](https://mp.weixin.qq.com/s/GltqsUTXLdXHEKnwsk17rw)
16. [WebRTC是怎么应对网络变化的](https://blog.csdn.net/yuanrxdu/article/details/80449740)
17. [WebRTC媒体服务器](https://zhuanlan.zhihu.com/p/33616446)