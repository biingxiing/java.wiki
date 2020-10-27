1. volatile的作用
   * 可见性
   * 防止指令重排 （被lock修饰的变量，会加一个lock前缀的汇编指令。若变量被修改后，会立刻将变量由工作内存回写到主内存中。确保变量前后的命令顺序不会变。）
        * 指令重排：虚拟机会按照自己的一些规则将程序的顺序打乱。提供程序执行效率。

2.java并发包下的常见类
   * Callable和Future 可以有效减小系统的响应时间，提供系统吞吐量
   * CountDownLatch
   * CyclicBarrier
   * Semaphore
   * Exchanger
