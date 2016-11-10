**本页会持续补充微信自身在使用PhxPaxos上遇到的一些问题以及一些经验**

### 关于磁盘的选择

PhxPaxos的写磁盘会产生比较多的随机写，所以对sata并不友好，建议在SSD的基础上使用PhxPaxos。
当然如果仍然想在sata上使用，则需要开发者自行实现LogStorage(参见[如何使用自己的存储以及网络模块来构建PhxPaxos](https://github.com/tencent-wechat/phxpaxos/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8%E8%87%AA%E5%B7%B1%E7%9A%84%E5%AD%98%E5%82%A8%E4%BB%A5%E5%8F%8A%E7%BD%91%E7%BB%9C%E6%A8%A1%E5%9D%97%E6%9D%A5%E6%9E%84%E5%BB%BAPhxPaxos))，以更好的适配sata磁盘。

### fdatasync的性能问题

在对磁盘进行分区的时候，如果不进行pagesize的对齐，会导致fdatasync的性能大幅下降，所以要先检查磁盘分区是否已进行pagesize对齐。

### fdatasync带来的写放大问题

fdatasync每次刷盘是以pagesize为最小单位进行（可能是4KB），那么在进行一些小数据的写入的时候，每次刷盘都会放大为4KB，从而使得IO出现瓶颈。解决这个问题可以通过调整options参数控制刷盘间隔，但这不是一个很好的做法，更好的做法是将多个写入合并成一次写入，从而使得一次fdatasync能写入更多的请求。目前我们内部版本已经支持合并写(`BatchPropose`)，我们会尽快merge到github上来。

### 关于PhxPaxos在LoadCheckpointState后会进行自杀

首先这里自杀的目的是为了方便程序以新的Checkpoint状态机数据来进行重启，那么会涉及到如何重启的问题。PhxPaxos只负责自杀，不负责重启，开发者需要自行解决重启的问题。我们微信内部一般会通过守护进程的方式来自动拉起工作进程。

其次当你使用到PhxPaxos多个Group的特性的时候，那么当多个Group整体落后非常多的时候，每个Group都需要各自进行Checkpoint的对齐，那么每个Group都要经历一次自杀的操作，想象如果有100个Group，那么程序可能要经过100次重启才能完成Checkpoint的对齐，效率非常低下。这时候开发者需要根据自己的业务特性，在`LoadCheckpointState`的函数过程中进行一些延缓等待操作，使得一次自杀可以完成更多Group的Checkpoint对齐。

### 关于SetHoldPaxosLogCount的设置

[状态机Checkpoint详解](https://github.com/tencent-wechat/phxpaxos/wiki/%E7%8A%B6%E6%80%81%E6%9C%BACheckpoint%E8%AF%A6%E8%A7%A3)提到，PaxosLog保留越多，就越少几率触发Checkpoint的同步，在有条件的情况下必然使保留越多越好。实际情况应该根据业务请求数据大小情况，算一下这个值对应的数据有多少，并根据自身的磁盘情况来决定，还有就是要算一下这个值对应的产生这么多请求需要的时间，实际就是你能容忍机器离线落后并不进行Checkpoint拉取的时间。

### 待持续补充