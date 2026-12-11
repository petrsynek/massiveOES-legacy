[← Documentation home](README.md)

# Installation notes

## The quick way

If you want to get quick access to the graphical user interface and get it working ASAP, download the [compiled versions](http://physics.muni.cz/~janvorac/massiveOES_build_for_windows7.zip). No installation needed, the software runs out of the box.

## The intermediate way

If you like to write scripts or want to modify some of the functions, download the source and install it with `python setup.py develop`. Please note, that this is not enough. You will also need to install the dependencies, which are

```text
lmfit
scipy
numpy
pandas
asteval
```

**Windows users** can download the dependencies from [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/).

You will gain access to the wide functionality of massiveOES. Together with `matplotlib`, this is a very efficient tool. No GUI will be available.

## The tough way

Want to use the GUI, but no compiled version is available for your platform? Or want to use the software with GUI and modify it for your needs? Then, download the source and install all the dependencies.

```text
asteval
chaco
enable
lmfit
numpy
pandas
Pillow
Pygments
traits
pyface
PyQt5
pyzmq
scipy
traitsui
```

**Windows users** can download the dependencies from [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/).

but remember that putting all the `traits` and `chaco` stuff to work may be a tough job. Perhaps, the [Canopy](https://www.enthought.com/products/canopy/) install of python can help you to do this.

EDIT: Last time I tried to make this work on Windows 7  with the repositories from the above source, it worked quite straightforward and the Canopy distribution was not necessary. Avoid compiling packages on your machine unless you know how to do it.

---

*Last updated on the original wiki: 2020-06-17.*
