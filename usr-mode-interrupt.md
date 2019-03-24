## 用户态驱动对中断处理的实现细节
目前x86/arm/rv在硬件上都没有全面的支持usr-mode interrupt(umi)，但相对而言rv已经有相关考虑了。
目前的想法是：

## x86-64现有机制上实现高性能的umi，思路如下：

1. 外设产生一个中断发送到中断控制器
1. 把中断控制器这个中断发送给CPU interface
1. CPU interface打断当前执行（当前可能在用户态，也可能在内核态。不过没关系）告诉OS去处理这个中断（在OS执行中断处理例程开始处，可能中断是被屏蔽了，OS需要在合适的时候enable中断）。

   1. 3.1 如果在用户态被外设中断打断，会有一个被打断点：此时执行 4. 步骤
   1. 3.2 如果在内核态被外设中断打断 思路一（eager method）：  会有多个个被打断点: 1)用户态被打断点（可能是用户主动syscall/产生了异常，或者用户态产生了中断，进入了内核态，这时的用户态被打断的地方）2）1个或多个内核态被打断点。所以os需要在内核直接执行drv的中断服务例程。然后恢复os被打断部分继续执行。 执行时序：os intr handler --> usr drv intr handler -->user drv other parts -->application OR into kernel again... 
   1. 3.2 如果在内核态被外设中断打断 思路二（lazy method）：我们的os架构支持 drv的不同代码部分即可在用户态执行，也可在内核态执行，那么drv的中断处理例程在内核态处理好了，比如设置好标记，让用户态驱动在获得控制权后能改执行后续处理。处理完毕后，内核返回得到用户态代码。执行时序：os intr handler --> 设置对usr drv的通知机制 --> 内核继续处理相关事务，直到必须要返回到用户态了（如果没进程ready,唤醒0号drv用户态 drv server）--> usr drv intr handler -->user drv other parts -->application OR into kernel again... 

1. OS对这个中断进行检查，发现这个中断打断了用户态的执行，是送给usr mode drv处理的，它会设置一个虚拟中断，将物理中断和虚拟中断连接在一起，把这个虚拟中断涉及的信息（中断号, 等....）加入到usr mode drv的堆栈中（模拟出一个用户态中断产生了）。
1. OS执行sysret(注意：没用iret, 因为syscall, sysret是x86-64的标配)，返回到usr mode drv的中断处理例程
1. usr mode drv的中断处理例程进行处理，处理之后直接返回到被打断的用户态代码继续执行。

## 在rv64的qemu/rocket层面上实现高性能的umi，思路如下： 
修改qemu，参考m-mode/s-mode的实现，让其支持u-mode的中断处理。然后让rcore能在其上运行。
