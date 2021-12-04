
Compile from source to get all functionality and ensure compatibility with your
system.

`DICOMautomaton` uses `CMake`. Use the usual commands to compile on `Linux`:

     $>  git clone https://gitlab.com/hdeanclark/DICOMautomaton/ && cd DICOMautomaton/ # or
     $>  git clone https://github.com/hdclark/DICOMautomaton/ && cd DICOMautomaton/
     $>  cd /path/to/source/directory
     $>  mkdir build && cd build/

Then, if building for `Debian`:

     $>  cmake ../ -DCMAKE_INSTALL_PREFIX=/usr
     $>  make && make package
     $>  sudo apt install -f ./*.deb

Or, if building for `Arch Linux`:

     $>  rsync -aC --exclude build ../ ./
     $>  makepkg --syncdeps --noconfirm # Optionally also [--install].

Otherwise, if installing directly (i.e., by-passing your package manager):

     $>  cmake ../ -DCMAKE_INSTALL_PREFIX=/usr
     $>  make && sudo make install

Direct installation on non-`Linux` systems is not officially supported. However,
`Docker` images can be built that are portable across non-`Linux` systems (see
below). 

