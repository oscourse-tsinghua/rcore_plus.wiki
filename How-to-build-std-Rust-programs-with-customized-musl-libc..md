工具链：
- Rust nightly
- xargo(rust-src)
  ```shell
  cargo install xargo
  rustup component add rust-src
  ```
- musl-gcc:
  ```shell
  # For macOS:
  brew install FiloSottile/musl-cross/musl-cross
  # For ubuntu
  sudo apt install musl-dev
  ```


在项目中：

```shell
rustup override set nightly
```

添加文件`.cargo/config`：
```toml
[target.x86_64-unknown-linux-musl]
# For macOS:
# linker = "x86_64-linux-musl-gcc"
rustflags = [
    "-C", "panic=abort",
    "-L", "<path/to/musl/lib>"
]
```

添加文件`Xargo.toml`：
```toml
[target.x86_64-unknown-linux-musl.dependencies]
std = {}
```

修改std源码，去掉unwind：

std位于目录`$(rustc --print sysroot)/lib/rustlib/src/rust/src/libstd`

修改`lib.rs`：
```diff
264c264
< #![feature(panic_unwind)]
---
> //#![feature(panic_unwind)]
328,330c328,330
< #[doc(masked)]
< #[allow(unused_extern_crates)]
< extern crate unwind;
---
> //#[doc(masked)]
> //#[allow(unused_extern_crates)]
> //extern crate unwind;
```

修改`Cargo.toml`：
```diff
23c23
< unwind = { path = "../libunwind" }
---
> #unwind = { path = "../libunwind" }
```

回到项目目录，编译：
```shell
# For Linux:
export TARGET_CC=musl-gcc
# For macOS:
export TARGET_CC=x86_64-linux-musl-gcc

xargo build --target x86_64-unknown-linux-musl
```