Notes on how to build `python-poppler-qt5` on Linux.
Tested on Fedora 30 in a virtualenv using python 3.7.3.

Install system dependencies:

    sudo dnf install python3-devel python3-qt5-devel python3-pyqt5-sip python3-sip-devel qt5-qtbase-devel

Add qmake to your PATH by adding this line in `~/.bashrc`:

    export PATH=/usr/lib64/qt5/bin/:"${PATH}"

Create the virtualenv:

```
mkdir ~/.local/venv
python3 -m venv ~/.local/venv/frescobaldi
source ~/.local/venv/frescobaldi/bin/activate
```

We need a couple of files that are not provided by PyPI and are needed to be able to build this package.
These files must be copied within the virtualenv:

```
sudo dnf install python3-sip-devel
cd /usr/lib64/python3.7/site-packages
cp sipconfig.py ~/.local/venv/frescobaldi/lib/python3.7/site-packages/
cp sipdistutils.py ~/.local/venv/frescobaldi/lib/python3.7/site-packages/
```

Now we can install using pip within the virtualenv. As last (old) release available on PyPI cannot be built, we must install from git:

```
pip install git+https://github.com/frescobaldi/python-poppler-qt5
```
