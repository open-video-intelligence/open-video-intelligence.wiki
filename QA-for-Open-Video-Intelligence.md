# Build
## Ubuntu
- **CMake version error** occurred when OpenTimelineIO was built.

  Please update CMake to the latest version via following command.
  ```
  $ git clone https://github.com/Kitware/CMake.git
  $ cd CMake
  $ ./bootstrap && make && sudo make install
  ```
- **no python-3.8-embed found error** occurred when open-video-intelligence was built.

  Please install python3-dev package via following command.
  ```
  $ sudo apt install python3-dev -y
  ```