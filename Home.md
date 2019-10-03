# Compiling on Ubuntu 16.04

- install clang-4.0:
  ```
  sudo apt-get install clang-4.0
  ```
- make it the default
  ```
  sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-4.0 100 \
  --slave /usr/bin/clang++ clang++ /usr/bin/clang++-4.0
  ```
- install rust
  ```
  wget -O - https://static.rust-lang.org/rustup.sh | sudo sh
  ```
