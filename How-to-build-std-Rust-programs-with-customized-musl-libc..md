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

首先定制并编译musl，之后在`build/lib`目录下应该能找到`libc.a`,`crt*.o`等文件。

这里我们需要做一步Hack，在`lib`中创建一个空的`libunwind.a`，以骗过Rust编译器：

```shell
cp libm.a libunwind.a
```

接下来，在项目目录下：

```shell
rustup override set nightly
```

添加文件`.cargo/config`：
```toml
[target.x86_64-unknown-linux-musl]
linker = "rust-lld"
rustflags = [
    "-C", "target-feature=-mmx,-sse,+soft-float",
    "-C", "panic=abort",
    "-L", "<path/to/musl/lib>"
]
```

添加文件`Xargo.toml`：
```toml
[target.x86_64-unknown-linux-musl.dependencies]
std = {}
```

编译：
```shell
# For Linux:
export TARGET_CC=musl-gcc
# For macOS:
export TARGET_CC=x86_64-linux-musl-gcc

xargo build --target x86_64-unknown-linux-musl
```