# Build from Source
## System Requirements
Microsoft Windows and Linux 2.4.x or higher

### User Requirements
  * Microsoft Windows or GNU/Linux (Kernel 2.4 or higher)
  * [Java Runtime Environment (JRE) 5 or higher](http://java.com/en/download/manual.jsp)

### Developer Requirements
  * [JDK 1.6 or higher](http://java.sun.com/javase/downloads/index.jsp)
  * [Microsoft Visual C++ 6.0 or higher](http://msdn.microsoft.com/en-us/visualc/aa336402.aspx)
  * [GCC – GNU Compiler Collection](https://gcc.gnu.org/)
  * [Eclipse SWT](https://www.eclipse.org/swt/)
  * [Eclipse IDE](http://www.eclipse.org/downloads/) (optional) 
  * [Ant 1.5 or higher](http://ant.apache.org/bindownload.cgi) (optional)
  * [Git](https://git-scm.com/downloads)
  * libx11-dev (linux)

### How to Build From Source on Linux
Checkout this repository and install all prerequisites. Build is architecture specific. If 32-bit version of JDK has been installed, use **build-linux-x86.xml** build file. If 64-bit version of JDK has been installed use **build-linux-x64.xml**.
+ Browse to the directory indic-keyboards
+ Place the Eclipse SWT JAR package in the same folder. The version which has been used is 3.4. Higher versions can also be used.
+ Run this code:
```
ant -f << build_filename.xml >> build -Dswt=<< the_swt_filename.jar >>
```
Ex:
```
ant -f build-linux-x86.xml build -Dswt=swt-swt-3.4-gtk-linux-x86.jar
```
After executing this, a file **libIndicKeyboards-x86.so.1.0** or **libIndicKeyboards-x86_64.so.1.0** will be created.

To clean the build, run:
```
ant -f build_filename.xml clean
```
The clean target will remove the dist folder along with other intermediate files.


### How to Build From Source on Windows
Microsoft Visual C++ is a must. To install Apache Ant, follow the steps [here](http://ant.apache.org/manual/index.html).
Then do the following:
+ Open Microsoft Windows Command Prompt which is packaged with Microsoft Visual C++
+ Browse to the directory containing the source
+ Run the following
```
ant -f << build_filename.xml >> build -Dswt=<< the_swt_filename.jar >>
```
Ex:
```
ant -f build-linux-x86.xml build -Dswt=swt-swt-3.4-gtk-linux-x86.jar
```
After executing this, two files **indic-keyboards-syshook.dll** and **indic-keyboards-opChars.dll** will be created.
+ Create the executable JAR by running the following
```
ant -f build_filename.xml jar -Dswt=the_swt_filename.jar
```
A new directory called **dist** will be created which will contain the complete package to run indic-keyboards.
### _"How to get started" can be found in GettingStarted wiki page_ ###