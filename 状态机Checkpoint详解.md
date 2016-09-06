# 为何需要Checkpoint

状态机是通过由PhxPaxos选出的有序Chosen value(PaxosLog)系列进行状态转移得到的，而这些状态本质上也是一堆数据，但是这堆数据是由开发者自己进行维护的，我们不能要求开发者在这份数据上**时刻**做到极其严格的正确性, 那么这份数据很有可能因为机器的一些异常或者重启导致丢失，从而影响了数据的正确性。

所以我们的做法是只相信自己的数据，于是乎每次启动(`RunNode`)的时候都会从0开始将所有的PaxosLog重新输入状态机(**重演**)，从而保证状态机数据的完整性。但这个做法缺陷是非常明显的，第一：PaxosLog是无限增长的，每次都重新遍历，重启效率必然很低。第二：由于每次都要遍历，那么这些数据无法删除，从而要求无限的磁盘空间，这是无法做到的。

# 以状态机的Checkpoint来启动PhxPaxos

Checkpoint的出现用于解决这个问题。我们不能要求开发者做到**时刻**的状态机数据正确，但要求开发者生成一个状态机的Checkpoint的时候，这份数据必须是正确的完整的。一个Checkpoint代表着一份**某一时刻**被固化下来的状态机数据，它通过`sm.h`下的`StateMachine::GetCheckpointInstanceID()`函数反馈它的精确时刻，于是每次启动的**重演**，我们只需要从这个时刻所指向PaxosLog位置开始而不是从0开始。下图描述了这一过程：
![](https://github.com/tencent-wechat/phxpaxos/blob/master/doc/images/start_with_checkpoint.jpg)