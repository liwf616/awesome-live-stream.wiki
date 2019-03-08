# voip IP_tos 选项

> 在IP头中，有一Type-of-Service字段，该字段描述了IP包的优先级和QoS选项，使用IP_TOS可以来设定该字段的值，以区分不同服务的优先级，linux 中可以用setsockopt函数设置ip\_tos的值，

Man 手册有ip_tos的说明：

 - IPTOS\_LOWDELAY: 用来为交互式通信最小化延迟时间.
 - IPTOS\_THROUGHPUT: 用来优化吞吐量.
 - IPTOS\_RELIABILITY: 用来作可靠性优化. 
 - IPTOS\_MINCOST: 应该被用作"填充数据"，对于这些数据，低速传输是无关紧要的．至多只能声明这些 TOS 值中的一个。其它的都是无效的，应当被清除。缺省时,Linux首先发送 IPTOS\_LOWDELAY 数据报, 但是确切的做法要看配置的排队规则而定。 一些高优先级的层次可能会要求一个有效的用户标识 0 或者 CAP\_NET_ADMIN 能力。

 
### 文章参考：
 - [voip IP_tos 选项](https://blog.csdn.net/voipmaker/article/details/8453864)