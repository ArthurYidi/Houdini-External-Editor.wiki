> Want to support your editor? [See here.](https://github.com/ArthurYidi/Houdini-External-Editor/wiki/Developers:-VEX,-HScript,-and-HOM-Editor-Configuration)

### Sublime

[VEX Syntax](https://packagecontrol.io/packages/VEX%20Syntax)

### Vim

Houdini comes with a syntax file for VEX.

    $HFS/houdini/public/syntax/vfl.vim

### PyCharm

**Configuring Interpreter**

Add Houdini's Python interpreter to your project. Ex:

    $HFS/Frameworks/Python.framework/Versions/Current/bin/python

**Configuring HOM**

Add the following folder to your Project Structure.

    $HFS/houdini/python2.7libs

Mark it as `Excluded`.
