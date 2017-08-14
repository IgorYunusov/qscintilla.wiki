*Qt 5.7.0 (MSVC 2015 - x86)

1. Download
2. Open the Qt command prompt (you can find it in the start menu)
3. Add Visual Studio compiler to the path by typing "C:\Program Files (x86)\Microsoft Visual Studio 10.0\VC\vcvarsall.bat"
4. Browse to where you extracted QScintilla using the "cd" command 
(for example, "cd C:\Users\igor\Documents\Qt\qscintilla"). If it's on another hard drive, use the "cd /D" command 
5. Type "cd Qt4Qt5" (without quotes)
6. Type "qmake" (without quotes)
7. Type "nmake" (without quotes)
8. Type "nmake install" (without quotes)
9. The dlls should now have been installed and the headers added to Qt
