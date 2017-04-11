Welcome to the FilesInfoReader wiki!

개발환경 구성
Python 3.4 버전 설치
python -m pip install --upgrade pip
pip install PySide --only-binary :all:
pip install -r requirements.txt
pip install pyinstaller
순서대로 명령어 실행

-----------------------------------------------------------
Kyungun@Kyungun-PC MINGW64 ~/Desktop/FilesInfoReader (master)
$ python --version
Python 3.4.4

Kyungun@Kyungun-PC MINGW64 ~/Desktop/FilesInfoReader (master)
$ pip install -r requirements.txt
Collecting pyside (from -r requirements.txt (line 1))
  Using cached PySide-1.2.4.tar.gz
Collecting XlsxWriter (from -r requirements.txt (line 2))
  Downloading XlsxWriter-0.9.6-py2.py3-none-any.whl (137kB)
Installing collected packages: pyside, XlsxWriter
  Running setup.py install for pyside
    Complete output from command c:\python34\python.exe -c "import setuptools, tokenize;__file__='C:\\Users\\Kyungun\\AppData\\Local\\Temp\\pip-build-z2umc24n\\pyside\\setup.py';exec(compile(getattr(tokenize, 'open', open)(__file__).read().replace('\r\n', '\n'), __file__, 'exec'))" install --record C:\Users\Kyungun\AppData\Local\Temp\pip-i3yi1ip8-record\install-record.txt --single-version-externally-managed --compile:
    Removing C:\Users\Kyungun\AppData\Local\Temp\pip-build-z2umc24n\pyside\pyside_package
    running install
    running build
    Python architecture is 64bit
    nmake not found. Trying to initialize the MSVC env...
    Searching MSVC compiler version 10.0
    error: Failed to find the MSVC compiler version 10.0 on your system.

    ----------------------------------------
Command "c:\python34\python.exe -c "import setuptools, tokenize;__file__='C:\\Users\\Kyungun\\AppData\\Local\\Temp\\pip-build-z2umc24n\\pyside\\setup.py';exec(compile(getattr(tokenize, 'open', open)(__file__).read().replace('\r\n', '\n'), __file__, 'exec'))" install --record C:\Users\Kyungun\AppData\Local\Temp\pip-i3yi1ip8-record\install-record.txt --single-version-externally-managed --compile" failed with error code 1 in C:\Users\Kyungun\AppData\Local\Temp\pip-build-z2umc24n\pyside
You are using pip version 7.1.2, however version 9.0.1 is available.
You should consider upgrading via the 'python -m pip install --upgrade pip' command.

Kyungun@Kyungun-PC MINGW64 ~/Desktop/FilesInfoReader (master)
$ python -m pip install --upgrade pip
Collecting pip
  Downloading pip-9.0.1-py2.py3-none-any.whl (1.3MB)
Installing collected packages: pip
  Found existing installation: pip 7.1.2
    Uninstalling pip-7.1.2:
      Successfully uninstalled pip-7.1.2
Successfully installed pip-9.0.1

Kyungun@Kyungun-PC MINGW64 ~/Desktop/FilesInfoReader (master)
$ pip install -r requirements.txt
Collecting pyside (from -r requirements.txt (line 1))
  Using cached PySide-1.2.4.tar.gz
Collecting XlsxWriter (from -r requirements.txt (line 2))
  Using cached XlsxWriter-0.9.6-py2.py3-none-any.whl
Installing collected packages: pyside, XlsxWriter
  Running setup.py install for pyside: started
    Running setup.py install for pyside: finished with status 'error'
    Complete output from command c:\python34\python.exe -u -c "import setuptools, tokenize;__file__='C:\\Users\\Kyungun\\AppData\\Local\\Temp\\pip-build-v5uk3h5k\\pyside\\setup.py';f=getattr(tokenize, 'open', open)(__file__);code=f.read().replace('\r\n', '\n');f.close();exec(compile(code, __file__, 'exec'))" install --record C:\Users\Kyungun\AppData\Local\Temp\pip-t705as85-record\install-record.txt --single-version-externally-managed --compile:
    Removing C:\Users\Kyungun\AppData\Local\Temp\pip-build-v5uk3h5k\pyside\pyside_package
    running install
    running build
    Python architecture is 64bit
    nmake not found. Trying to initialize the MSVC env...
    Searching MSVC compiler version 10.0
    error: Failed to find the MSVC compiler version 10.0 on your system.

    ----------------------------------------
Command "c:\python34\python.exe -u -c "import setuptools, tokenize;__file__='C:\\Users\\Kyungun\\AppData\\Local\\Temp\\pip-build-v5uk3h5k\\pyside\\setup.py';f=getattr(tokenize, 'open', open)(__file__);code=f.read().replace('\r\n', '\n');f.close();exec(compile(code, __file__, 'exec'))" install --record C:\Users\Kyungun\AppData\Local\Temp\pip-t705as85-record\install-record.txt --single-version-externally-managed --compile" failed with error code 1 in C:\Users\Kyungun\AppData\Local\Temp\pip-build-v5uk3h5k\pyside\

Kyungun@Kyungun-PC MINGW64 ~/Desktop/FilesInfoReader (master)
$ ^C

Kyungun@Kyungun-PC MINGW64 ~/Desktop/FilesInfoReader (master)
$ pip install PySide --only-binary :all:
Collecting PySide
  Downloading PySide-1.2.2-cp34-none-win_amd64.whl (43.3MB)
Installing collected packages: PySide
Successfully installed PySide-1.2.2

Kyungun@Kyungun-PC MINGW64 ~/Desktop/FilesInfoReader (master)
$ pip install -r requirements.txt
Requirement already satisfied: pyside in c:\python34\lib\site-packages (from -r requirements.txt (line 1))
Collecting XlsxWriter (from -r requirements.txt (line 2))
  Using cached XlsxWriter-0.9.6-py2.py3-none-any.whl
Installing collected packages: XlsxWriter
Successfully installed XlsxWriter-0.9.6

-------------------------------------------