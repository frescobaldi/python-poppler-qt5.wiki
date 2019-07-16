Notes on how to build `python-poppler-qt5` on Linux and Windows.

## Linux

Tested on Fedora 30 in a virtualenv using python 3.7.3.

Install the dependencies for Fedora and other RPM-based distros:

    sudo dnf install poppler-devel poppler-qt5-devel \
    python3-devel python3-pyqt5-sip python3-sip-devel \
    python3-qt5-devel qt5-qtbase-devel

Install the dependencies for Debian and derivatives:

    sudo apt install ...

Add qmake to your PATH by adding this line in `~/.bashrc`:

    export PATH=/usr/lib64/qt5/bin/:"${PATH}"

Create the virtualenv:

```
mkdir ~/.local/venv
python3 -m venv ~/.local/venv/frescobaldi
source ~/.local/venv/frescobaldi/bin/activate
```

Let's install the dependencies:

    pip install sip PyQt5 PyQt5-sip

In order to build python-poppler-qt5, we need a couple of files that are not present in any PyPI package.
These files are provided by `python3-sip-devel` and must be copied within the virtualenv:

```
cd /usr/lib64/python3.7/site-packages
cp sipconfig.py ~/.local/venv/frescobaldi/lib/python3.7/site-packages/
cp sipdistutils.py ~/.local/venv/frescobaldi/lib/python3.7/site-packages/
```

Now we can install it using pip within the virtualenv. As last (old) release available on PyPI cannot be built, we must install from git:

```
pip install git+https://github.com/frescobaldi/python-poppler-qt5
```

These are the python modules installed in the virtualenv:

```
$ pip freeze
PyQt5==5.12.3
PyQt5-sip==4.19.14
python-poppler-qt5==0.24.2
sip==4.19.8
```


**TODO** - it's not working yet, here's the error message:

```
>>> import popplerqt5
Traceback (most recent call last):
  File "<stdin>", line 1, in <module>
ImportError: /lib64/libQt5Core.so.5: version `Qt_5_PRIVATE_API' not found (required by /home/fede/.local/venv/frescobaldi/lib64/python3.7/site-packages/PyQt5/QtCore.so)
```


## Windows

If you use Windows or Mac, you can manually download the files from the [4.19 branch of usptream repository](https://www.riverbankcomputing.com/hg/sip/file/345665372f96). These are the direct links:

```
https://www.riverbankcomputing.com/hg/sip/raw-file/79f89221765d/sipdistutils.py

```

These files should be copied in the correct Windows path, e.g. `AppData\Roaming\Python\Python37\site-packages`, or any virtualenv you might have created.

TO BE COMPLETED
