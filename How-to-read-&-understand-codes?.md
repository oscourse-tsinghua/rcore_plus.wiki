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