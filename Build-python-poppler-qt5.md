## Build on Fedora

Some notes on how to build python-poppler-qt5 on Fedora.
Tested in a Fedora 34 toolbox container.

Install the dependencies:

```
sudo dnf install poppler-qt5-devel sip-devel python3-sip-devel python3-qt5-devel
```

Temporarily add `qmake` binary path to the PATH variable:

    export PATH=$PATH:/usr/lib64/qt5/bin

NOTE: `qt6-qtbase-devel` package contains `/usr/bin/qmake`, so this won't be needed in Qt6.

Clone the repository and enter the directory:

```
git clone git@github.com:frescobaldi/python-poppler-qt5.git
cd python-poppler-qt5
```

Build and install:

```
python3 setup.py build
sudo python3 setup.py install
```

