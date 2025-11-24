# A-complete-guide-for-installing-Code-Blocks-25.03-MinGW-Raylib
This repository should help you install raylib on your machine without any problem.
Feel free to ask me any question you have.😊


                Complete Guide: Code::Blocks 25.03 + MinGW + Raylib Installation (Graphics Library)
                                                Updated: 25.03

  If you already have another version of Code::Blocks installed,you must remove it completely before installing a new version.
Uninstalling Code::Blocks (Recommended via Revo Uninstaller)
  1.	Download Revo Uninstaller Free:
    https://www.revouninstaller.com/revo-uninstaller-free-download/
  2.	Install and open Revo Uninstaller.
  3.	Find Code::Blocks, right-click → Uninstall.
  4.	After the official uninstaller finishes, select Advanced Scan.
  5.	Delete all remaining Code::Blocks registry paths and files.
    ⚠ DO NOT delete items highlighted in red!

  Download Code::Blocks 25.03 with MinGW
  Search in your browser: codeblocks-25.03mingw-setup.exe, and click the official link from SourceForge.

Installing Code::Blocks 25.03
  1.	Download the “…with MinGW” installer from SourceForge.
      (This version includes the GNU GCC compiler.)
  2.	Run the .exe installer.
      Keep all components checked! Especially: MinGW — this is the compiler, do not uncheck it!
  3.	When Code::Blocks starts for the first time, a popup may appear asking to choose the compiler.
      Select the third option: “Yes, associate C/C++… with this compiler.”
  4.	Verify the compiler setup:
          o	Go to Settings → Compiler
          o	Selected compiler: GNU GCC Compiler
          o	Toolchain executables → Compiler’s installation directory: C:\Program Files\CodeBlocks\MinGW

Installing Raylib for Code::Blocks
  1.	Extract the provided Raylib ZIP in C:\
    Rename the folder to something simple, e.g.:
        o	C:\raylib4
  2.	Open CMD as administrator and run:
        o	cd C:\raylib4
        o	mkdir build
        o	cd build
  3.	Verify that inside C:\raylib4 you have the correct files:
        o	include/raylib.h
        o	lib/libraylib.a
        o	include/raymath.h
  4.	Copy the Raylib files into Code::Blocks MinGW folders:
        o	raylib.h → C:\Program Files\CodeBlocks\MinGW\include
        o	raymath.h → C:\Program Files\CodeBlocks\MinGW\include
        o	libraylib.a → C:\Program Files\CodeBlocks\MinGW\lib

Configuring Code::Blocks for Raylib
    1.	Open Settings → Compiler → Global Compiler Settings.
    2.	Open the Search directories tab:
          o	Compiler → Add C:\Program Files\CodeBlocks\MinGW\include
          o	Linker → Add C:\Program Files\CodeBlocks\MinGW\lib
    3.	Go to Linker settings → Link libraries → Add the following in this order:
          o	raylib
          o	winmm
          o	gdi32
          o	opengl32
    4.	Save and close.


You're done!
  Raylib is now fully installed and configured in Code::Blocks.
  You can start creating 2D and 3D graphical applications.
  If you need help creating your first Raylib project, compiling errors, or writing sample code, feel free to ask!







Copyright: Prof. Geangu Iulia & Cristache Mihnea Andrei
Date: 11.24.2025
Version: 1.0
