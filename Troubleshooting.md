<img src="https://github.com/biocompwebs/scipion/wiki/images/scipion_logo.gif" align="left" vspace="6" width="250"> <br><br>
***
This page compiles a list of common errors that can appear when using Scipion.

* When launching Eman boxing protocol:
If you see an error like '_Cannot mix incompatible Qt library (version 0x40806) with this library (version 0x40804)_'. This means the Qt installed on your computer is conflicting with the Qt distributed with EMAN2. In most cases it gets solved by removing the Qt that comes with EMAN2 from EMAN2DIR/extlib/lib. 