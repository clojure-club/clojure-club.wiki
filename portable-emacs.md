# Setting up a portable emacs config (so you can run it from a Dropbox folder etc.)

Based o  n http://www.braveclojure.com/basic-emacs/#1__Installation

1. Download a 64-bit build of Emacs for Windows from [emacs-w64](http://emacsbinw64.sourceforge.net/) and unzip it in your Dropbox (it should create a folder called `emacs`
2. In the emacs folder, create another folder called home
3. `cd` into the new `home` folder and run
   ```asdas
   git clone https://github.com/flyingmachine/emacs-for-clojure.git ~/.emacs.d
   ```
3. Save the following content as `runemacs.bat`  in the emacs folder:
   ```
   set HOME=.\home\
   bin\runemacs.exe %*
   ```
4.
