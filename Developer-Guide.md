## Setup
Get the latest version of BigFrame.

    $ git clone https://github.com/bigframeteam/BigFrame.git

## Eclipse
We use a combination of vim and Eclipse to develop BigFrame. It is often handy to use Eclipse when you need to cross-reference a lot to understand the code or to run the debugger. Since some parts of the codes in BigFrame are written in Scala, you will need the Scala IDE for Eclipse to work with.

1. Download Eclipse (Eclipse IDE for Java Developers) from http://www.eclipse.org/downloads/
2. Install the Scala IDE for Eclipse plugin. See http://scala-ide.org/download/current.html

To generate the Eclipse project files, do

    $ sbt/sbt eclipse

## Build
To build BigFrame from source, execute the the command,
    
    sbt/sbt assembly