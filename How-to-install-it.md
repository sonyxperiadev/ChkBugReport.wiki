[[Home]]

## Download

ChkBugReport does not have an installer, to install it you just need to download the latest **chkbugreport-*.jar** from the **Code/Downloads** section (https://github.com/sonyericssondev/ChkBugReport/downloads) and rename it to **chkbugreport.jar**.

To execute it, just run `java -jar chkbugreport.jar` from a command line.

For example, (in case you are using Linux or Mac OSX in command line) if you downloaded it to $HOME/Downloads, and you have a bugreport at $HOME/tmp/bugreport.txt, from the command line run:

    java -jar $HOME/Downloads/chkbugreport.jar $HOME/tmp/bugreport.txt

## Wrapper script

If you are using Linux or Mac OSX, you could use the wrapper script:

    #!/bin/sh

    MC=Main
    DIR=$HOME/bin
    JAR=$DIR/chkbugreport.jar
    CP=$JAR

    if [ ! -f $JAR ]; then
      echo "For this script to work properly, copy the jar file to $JAR"
      exit 1
    fi

    java -classpath $CP $MC "$@"

To set up the script:

* Save this script (or download it from the **Code/Downloads** section) in $HOME/bin/
* Make it executable (`chkmod +x $HOME/bin/chkbugreport`)
* Download **chkbugreport.jar** at the same location
* Make sure $HOME/bin is in your PATH (append `export PATH=$HOME/bin:$PATH` to **$HOME/.profile**. NOTE: you might need to log off and back in again for this to take effect.).

Then you could just execute `chkbugreport bugreport.txt` anywhere.
