## 比较难懂的代码
- arch/x86_64/idt.rs
```
        let entries = unsafe{ &mut *(&mut idt as *mut _ as *mut [Entry<HandlerFunc>; 256]) };
...
            if ring3.contains(&(i as u8)) {
...
```

- enlarge_heap()
?

- Cpu::new 
```
        Cpu {
            gdt: GlobalDescriptorTable::new(),
            tss: TaskStateSegment::new(),
            double_fault_stack: [0u8; 0x100],
        }
    }
```
why 0x100? for double fault stack?


- ProcessorInner
```
struct ProcessorInner {
    id: usize,
    proc: Option<(Tid, Box<Context>)>,
    loop_context: Box<Context>,
    manager: Arc<ThreadPool>,
}
```

- current_thread
```
/// Get current thread
///
/// FIXME: It's obviously unsafe to get &mut !
pub fn current_thread() -> &'static mut Thread {
    use core::mem::transmute;
    let (process, _): (&mut Thread, *const ()) = unsafe { transmute(processor().context()) };
    process
}
```
context()?

- struct Thread in process/structs.rs, struct Thread in rcore-thread/thread_pool.rs, trait rcore_thread::thread_pool::Context in rcore-thread/thread_pool.rs 的关系？
process::structs::Thread代表rcore中占用cpu动态运行的thread, 它需要实现trait rcore_thread::Context设定的函数switch_to，以完成线程之间的切换。rcore所有的线程集中在struct ThreadPool的threads: Vec<Mutex<Option<Thread>>>中。Vec<Mutex<Option<Thread>>>的Thread是指struct Thread in rcore-thread/thread_pool.rs。 rcore-thread::thread_pool::Thread包含了context: Option<Box<Context>>这个结构，这里的Option<Box<Context>>中的Context是指trait rcore_thread::thread_pool::Context，但用Box包起来了，所以实际上这个Box中包含两个内容(&mut process::structs::Thread, trait rcore_thread::thread_pool::Context的vtable of functions *const ()) 。下面的代码显示了如何通过Processor-->ProcessorInner-->proc: Option<(Tid, Box<Context>)>--> Thread的过程。

```
## in process/mod.rs
pub fn current_thread() -> &'static mut Thread {
    use core::mem::transmute;
    let (process, _): (&mut Thread, *const ()) = unsafe { transmute(processor().context()) };
    process
}
```

- process,thread是如何释放的？
```
impl ThreadPool {
...
    fn exit_handler(&self, proc: &mut Thread) {
        // wake up waiter
        if let Some(waiter) = proc.waiter {
            self.wakeup(waiter);
        }
        // drop its context 完成thread的释放，如果process的thread是最后一个，process也释放
        proc.context = None;
    }
```
1. ThreadPool::exit函数会设置thread的推出标记 self.set_status(tid, Status::Exited(code));

2. Processor::run函数从switch_to中退出后，会进一步调用inner.manager.stop(tid, context);
即这个ThreadPool::stop函数。这个stop函数在proc.status==Status::Exited(_)时，会调用exit_handler

- `unsafe impl Send for MemoryArea {}` in memory_set/mod.rs
为何是
```
#[derive(Debug, Clone)]
pub struct MemoryArea {
    start_addr: VirtAddr,
...
unsafe impl Send for MemoryArea {}
```
而不是
```
#[derive(Debug, Clone， Send)]
pub struct MemoryArea {
    start_addr: VirtAddr,
```
