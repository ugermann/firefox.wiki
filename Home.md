# Compiling on Ubuntu 16.04

- install clang-4.0:
  ```
  sudo apt-get install clang-4.0
  ```
- make clang-4.0 the default
  ```
  sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-4.0 100 \
  --slave /usr/bin/clang++ clang++ /usr/bin/clang++-4.0
  ```
- install rust (run this under your regular user account, no need to run this as root)
  ```
  wget -O - https://static.rust-lang.org/rustup.sh | sh
  ```
- install mercurial via pip2 (Mozilla recommends installing via pip)
  ```
  sudo pip2 install --upgrade Mercurial
  ```
- Build Firefox
  ```
  ./mach bootstrap
  ./mach build
  ```
 
