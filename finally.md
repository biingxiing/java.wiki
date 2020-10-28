* 定义：通常定义下，运行到finally对应的try的代码块时，finally的代码总会得到执行。
       更加通常的说法是：finally应该在控制转移语句之前得到执行，控制转移语句包括return，throw，break，continue:
                      return和throw把程序控制权交给他的调用方，而break，continue的控制权交给本地方法。
* jvm是会将finally当做subroutine查到try或者catch 控制转移语句之前，但是在执行subroutine之前，jvm会把try或者catch的返回值保存在本地变量表中，待subroutine执行后再把本地变量表中的值取出返回。值得注意的是subroutine同样可以操作本地变量表里面的值。

参考：https://developer.ibm.com/zh/articles/j-lo-finally/