Welcome to developer documentation of IFuzzer. IFuzzer is an open source, language independent fuzzer written in Python and Java. This documentation is aimed at developers those who want to use IFuzzer, as well as anyone interested in developing and improving IFuzzer's design and performance. 


## Getting IFuzzer Source
Mirrored from stable version of repository https://github.com/vspandan/IFuzzer1.git  
It is recommended to use this stable repository, which can be downloaded following ways:  

Using git :

git clone https://github.com/vspandan/IFuzzer.git

Download as Zip :

https://github.com/vspandan/IFuzzer/archive/master.zip

## Dependencies
* GIT/Mercurial for downloading IFuzzer or target application source code
* JDK-7 (Jython works well with this version)
* Jython 2.7.0
* Python
* pip/setuptools for Python and Jython
* autoconf2.13
* [jsbeautify](https://pypi.python.org/pypi/jsbeautifier) module for Python and Jython
* [lizard](https://pypi.python.org/pypi/lizard/) module for Python and Jython
* ANTLR (antlr-4.5-rc-2-complete.jar)
* Valgrind  
If required:  
* libX11-dev libxext-dev libxrender-dev libxtst-dev libxt-dev