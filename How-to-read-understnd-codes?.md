## 比较难懂的代码
- arch/x86_64/idt.rs
```
        let entries = unsafe{ &mut *(&mut idt as *mut _ as *mut [Entry<HandlerFunc>; 256]) };
```