# Microsoft Visual Studio Code 

Microsoft Visual Studio Code is a free cross-platform (Windows/Mac/Linux) IDE that we will be using both for training, and eventually for robot development.  It will be the official IDE for FIRST in 2019 (this is a change from past years, in which Eclipse was the officially supported IDE). 

https://code.visualstudio.com/

After installing, also install the “Java Extension Pack” (File > Preferences > Extensions).
 
# OpenJDK binary distribution:

http://jdk.java.net/11/

Unzip this and then copy the jdk-11 tree to a known location, such as under Program Files (for Windows).  The location is important as Visual Studio Code needs to be configured to use it.

The Oracle JDK should also work if you happen to have that installed already, or choose to download it instead.  Again, you'll need to know where it's installed.
  
## Configuring Visual Studio Code to use the JDK

Under File > Preferences > Settings, search for java.home, and configure it to reference the installed location.  In the settings file, it will look something like this; note the escaped (double) backslashes in the path.

`{`
`    "java.home":"c:\\Program Files\\jdk-11"`
`}`

## Adding JDK bin directory to your PATH

On Windows Settings, search for Environment Variables and select "Edit environment variables for your account".  Then modify the PATH setting to add the jdk's `bin` subdirectory to the path: `c:\Program Files\jdk-11\bin` (substitute the correct path if you installed it somewhere else).