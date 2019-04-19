Way #1:
```
cd kernel
make run arch=x86_64 mode=debug

qemu-system-x86_64 -smp cores=4 -drive format=raw,file=target/x86_64/debug/bootimage.bin -serial mon:stdio -m 4G -device isa-debug-exit -drive format=qcow2,file=../user/build/x86_64.qcow2,media=disk,cache=writeback,id=sfsimg,if=none -device ahci,id=ahci0 -device ide-drive,drive=sfsimg,bus=ahci0.0 -nographic  -S -s

# in another terminal
cd kernel
gdb target/x86_64/debug/rcore 
(gdb) b _start
(gdb) continue
## meet some crash
(gdb) where
```

Way #2:
```
cd kernel
make debug arch=x86_64 mode=debug
```

Way #3:
```
cd kernel
make run arch=x86_64 mode=debug
# in QEMU
# Press C-a c
/ # QEMU 3.1.0 monitor - type 'help' for more information
(qemu) gdbserver
Waiting for gdb connection on device 'tcp::1234'
(qemu)
# in another terminal
gdb target/x86_64/debug/rcore -x ../tools/gdbinit
```