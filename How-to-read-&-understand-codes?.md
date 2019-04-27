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