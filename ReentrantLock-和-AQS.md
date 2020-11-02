AQS:AbstractQueuedSynchronizer 提供了一个原子式管理同步状态，阻塞和唤醒线程功能和队列模型的简单框架。
    当有自定义同步器接入AQS时，只需要重写向外提供的api中用到的方法即可。
juc包很多类都继承自AQS
* ReentrantLock,利用AQS保持锁的次数
* Semaphore 使用AQS同步状态来保存信号量的当前计数
* CountDownLatch 使用AQS同步状态来表示计数
* 