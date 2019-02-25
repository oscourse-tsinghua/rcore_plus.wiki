## plan
 - long term: porting glibc, rustc, add all kinds of apps(GUI, net, games,...) in rcore.
 - middle term: porting musl, rust std on x86-64/aarch64/rv32/64
 - short term: porting litc and some C apps on x86-64

## 2019.02.25
 - jyk: support simple Biscuit programs on AArch64: echo, hello, cat

## 2019.02.24
 - wrj: 
    - support set fs base (for TLS)
    - then met unknown bug on musl (access address 0). it's hard to debug without backtrace...
    - Biscuit litc has only one TLS variable: `errno`. Just remove `__thread` from `litc.[c|h]`, then a lot of programs are runnable.

## 2019.02.22
 - wrj: update fs. refactor. implementing mmap.
 - jyk: read/repeat wrj's work

## 2019.02.21
 - wrj:
   - support simple Biscuit programs: echo, hello, cat
   - success to build std with customized musl using xargo

## 2019.02.20
 - wrj: modify rcore syscall id to [Linux64](https://syscalls64.paolostivanin.com). prepare [rcore-user](https://github.com/wangrunji0408/rcore_user/tree/linux64-syscall) repo. 

## 2019.02.19
 - cy: analyze litc in biscuit. found litc is a customized libc for C/C++ apps(such as redis, nginx) on biscuit x86-64
 - wrj: found musl is statically linked to Rust std, hard to customize. begin port litc on rcore x86-64

## 2019.02.18
 - cy: try to run&analyze biscuit. install goland IDE, clion IDE
 - wrj: try to analyze musl libc

## 2019.02.17
 - cy: read biscuit osdi'18 paper
 - wrj: write a analysis doc for syscalls in biscuit

## reference
 - [litc](https://github.com/mit-pdos/biscuit/tree/master/biscuit/user)
 - [musl](http://www.musl-libc.org/)