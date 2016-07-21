Welcome to the OneSkyWalker/protobuf-java-examples

BTW, I wish the [_Protocol Buffers_ wiki](https://github.com/google/protobuf/wiki) would link to Wikis such as this one which offer examples/sample code.  It might have made my life easier when embarking on my effort.

I wanted to write software on my Windows 7 workstation to parse and print the Denver RTD real-time data feed in files TripUpdate.pb and VehiclePosition.pb.  Those files can be accessed via the [_Real-Time Data Feeds Documentation_ wiki page](http://www.rtd-denver.com/gtfs-developer-guide.shtml#realtime-feeds).  Please note that it is necessary to request and obtain a username and password in order to download the TripUpdate.pb and VehiclePosition.pb files.

Please note that I am a novice Java programmer but I know C, Perl, and other more obscure languages.  I did not want to download an elaborate Java framework (such as Eclipse) but rather wanted to use Java from the DOS command line.

# Using a Java JDK with a Java JRE at a different level on Windows 7

It seems silly in retrospect, but I had trouble with message, "Error: Could not find or load main class HelloWorld" when I first attempted to run a simple Java program.  It turned out that a Java JRE from my company's web site was installed on my workstation.  I needed to download and install a Java JDK from Oracle.com to get a java compiler (javac).  In order to keep running my company's version of Java in most cases (that is, not use the JDK which I had downloaded), I had to use administrative authority to reconfigure symbolic links in a directory in the Windows path:

    C:\ProgramData\Oracle\Java\javapath>dir /od
     Volume in drive C has no label.
     Volume Serial Number is B209-7A70

     Directory of C:\ProgramData\Oracle\Java\javapath

    07/13/2016  10:42 PM    <SYMLINK>      java.exe [C:\Program Files (x86)\Java\jre1.8.0_60\bin\java.exe]
    07/13/2016  10:43 PM    <SYMLINK>      javaw.exe [C:\Program Files (x86)\Java\jre1.8.0_60\bin\javaw.exe]
    07/13/2016  10:43 PM    <SYMLINK>      javaws.exe [C:\Program Files (x86)\Java\jre1.8.0_60\bin\javaws.exe]
    07/13/2016  10:47 PM    <SYMLINK>      javac.new.bad [C:\Program Files\Java\jdk1.8.0_92\bin\javac.exe]
    07/13/2016  10:55 PM    <SYMLINK>      java.new.exe [C:\Program Files\Java\jdk1.8.0_92\bin\java.exe]
    07/13/2016  10:55 PM    <SYMLINK>      javaw.new.exe [C:\Program Files\Java\jdk1.8.0_92\bin\javaw.exe]
    07/13/2016  10:55 PM    <SYMLINK>      javaws.new.exe [C:\Program Files\Java\jdk1.8.0_92\bin\javaws.exe]
    07/14/2016  03:44 PM                43 javac.new.bat
    07/14/2016  03:47 PM    <DIR>          .
    07/14/2016  03:47 PM    <DIR>          ..
                   8 File(s)             43 bytes
                   2 Dir(s)  161,487,581,184 bytes free

    C:\ProgramData\Oracle\Java\javapath>

As indicated above, I had to create a javac.new.bat file:

    C:\ProgramData\Oracle\Java\javapath>type javac.new.bat
    @ECHO OFF >NUL
    \Progra~1\Java\jdk1.8.0_92\bin\javac.exe %*
    C:\ProgramData\Oracle\Java\javapath>

Use the Windows mklink command to create a symbolic link such as those shown above:

    C:\ProgramData\Oracle\Java\javapath>mklink javac.new.bad "\Program Files\Java\jdk1.8.0_92\bin\javac.exe"
    symbolic link created for javac.new.bad <<===>> \Program Files\Java\jdk1.8.0_92\bin\javac.exe

    C:\ProgramData\Oracle\Java\javapath>

The mklink command requires Windows administrator privilege.  To open a DOS window on Windows 7 which has administrator privileges, right-click on _Command Prompt_ on the Windows _Start_ menu, and then click _Run as administrator_.

As shown above, the DIR command will display symbolic links.  It is also possible to create hard links with the mklink command:

    C:\Pittman\RTD>mklink /h ListBusInfo.java Java\ListBusInfo\ListBusInfo.NoFlags.java
    Hardlink created for ListBusInfo.java <<===>> Java\ListBusInfo\ListBusInfo.NoFlags.java

    C:\Pittman\RTD>

To the DIR command, a hard link looks like an ordinary file.  If you suspect that a given file is also hard linked from another file, use the fsutil command to confirm that suspicion:

    C:\Pittman\RTD>fsutil hardlink list ListBusinfo.java
    \Pittman\RTD\ListBusInfo.java
    \Pittman\RTD\Java\ListBusInfo\ListBusInfo.NoFlags.java

    C:\Pittman\RTD>

Like the mklink command, the fsutil command requires Windows administrator privilege.

Erasing one of the hard links does not erase the underlying file.  The file can still be accessed from the remaining hard link(s).

# Using protobuf on Windows 7

I downloaded and installed the Protocol Compiler 2.6.1 binary for Windows from the [_Download Protocol Buffers_ web page](https://developers.google.com/protocol-buffers/docs/downloads).  I extracted contents of the protoc-2.6.1-win32.zip file using WinZip 11.0.  The .\protoc\readme.txt file says, "You will still need to download the source code package in order to obtain the Java or Python runtime libraries.  Get it from: https://github.com/google/protobuf/releases/".

So I downloaded the Protocol Buffers 2.6.1 full source from the _[Download Protocol Buffers_ web page](https://developers.google.com/protocol-buffers/docs/downloads) and extracted contents of the protobuf-2.6.1.tar.gz using WinZip 11.0.  I made sure to use the _Use folder names_ option when extracting.  

I attempted to follow "Installation - Without Maven" instructions in .\protobuf-2.6.1\java\README.txt but was not successful.  I downloaded apache-maven-3.3.9-bin.zip from http://maven.apache.org/download.cgi and followed instructions at http://maven.apache.org/install.html to install Maven.  I then followed "Installation - With Maven" instructions in .\protobuf-2.6.1\java\README.txt to get the Protocol Buffers package installed.

I needed to create a SETUP.BAT file to run in a DOS window to set relevant DOS environment variables for Java and Maven:

    C:\Pittman\RTD>type SETUP.BAT
    set JAVA_HOME=C:\Program Files\Java\jdk1.8.0_92\
    set PATH=%PATH%;\Pittman\RTD\Maven\apache-maven-3.3.9\bin\;\Pittman\RTD\protoc\
    set CLASS_PATH=\Pittman\RTD\Java\protobuf-2.6.1\java\classes\;\Pittman\RTD\Java\protobuf-2.6.1\java\target\classes\;
    C:\Pittman\RTD>

I followed instructions on the [_Protocol Buffer Basics: Java_ web page](https://developers.google.com/protocol-buffers/docs/javatutorial) to compile the addressbook.proto file to produce a Java file which contains the classes required to read and write an Address Book:

    C:\Pittman\RTD\Java\protobuf-2.6.1\examples>..\..\..\protoc\protoc --java_out=. addressbook.proto

    C:\Pittman\RTD\Java\protobuf-2.6.1\examples>dir *.java /s
     Volume in drive C has no label.
     Volume Serial Number is B209-7A70

     Directory of C:\Pittman\RTD\Java\protobuf-2.6.1\examples\com\example\tutorial

    07/20/2016  01:45 PM            90,643 AddressBookProtos.java
                   1 File(s)         90,643 bytes

         Total Files Listed:
                   1 File(s)         90,643 bytes
                   0 Dir(s)  160,365,887,488 bytes free

    C:\Pittman\RTD\Java\protobuf-2.6.1\examples>

When compiling protoc examples, I looked in the .\protobuf-2.6.1\examples\Makefile to understand how to compile the examples, but command `javac.new AddPerson.java ListPeople.java com/example/tutorial/AddressBookProtos.java` failed with errors such as:

    AddPerson.java:68: error: package AddressBook does not exist
        AddressBook.Builder addressBook = AddressBook.newBuilder();
                   ^

It turned out that I needed to specify an extra class path when compiling (in addition to those set by the SETUP.BAT file described above):

    C:\Pittman\RTD\Java\protobuf-2.6.1\examples>javac.new -cp %CLASS_PATH%;.\com\example\tutorial AddPerson.java ListPeople.java com/example/tutorial/AddressBookProtos.java

    C:\Pittman\RTD\Java\protobuf-2.6.1\examples>

I also need to specify the extra class path when running the example:

    C:\Pittman\RTD\Java\protobuf-2.6.1\examples>java.new -cp %CLASS_PATH%;.\com\example\tutorial AddPerson AddrBook
    AddrBook: File not found.  Creating a new file.
    Enter person ID: 123
    Enter name: Joe Blow
    Enter email address (blank for none): Joe@Blow.com
    Enter a phone number (or leave blank to finish):

    C:\Pittman\RTD\Java\protobuf-2.6.1\examples>java.new -cp %CLASS_PATH%;.\com\example\tutorial ListPeople AddrBook
    Person ID: 123
      Name: Joe Blow
      E-mail address: Joe@Blow.com

    C:\Pittman\RTD\Java\protobuf-2.6.1\examples>

# Printing real-time feed data in files

I downloaded the gtfs-realtime.proto file from the [_GTFS Realtime Overview_ web page](https://developers.google.com/transit/gtfs-realtime/).  I followed instructions on the [_Protocol Buffer Basics: Java_ web page](https://developers.google.com/protocol-buffers/docs/javatutorial) to compile the gtfs-realtime.proto file which produced a Java file which contains the classes required to read and write a file which contains a GTFS real-time data feed:

    C:\Pittman\RTD\Java\ListBusInfo>..\protoc\protoc --java_out=. gtfs-realtime.proto

    C:\Pittman\RTD\Java\ListBusInfo>dir *.java /s
     Volume in drive C has no label.
     Volume Serial Number is B209-7A70

     Directory of C:\Pittman\RTD\Java\ListBusInfo\com\google\transit\realtime

    07/20/2016  02:05 PM           762,110 GtfsRealtime.java
                   1 File(s)        762,110 bytes

         Total Files Listed:
                   1 File(s)        762,110 bytes
                   0 Dir(s)  160,364,044,288 bytes free

    C:\Pittman\RTD\Java\ListBusInfo>

I wrote a ListBusInfo.java file which can be downloaded from the [_Code_ tab](https://github.com/OneSkyWalker/protobuf-java-examples).  Since this GitHub, a file can not be downloaded by right-clicking on it and clicking _Save Link As..._.  Instead, one must click on the file to view it, click the _Raw_ button, and then use the browser _Save Page_ function to save the file.  Sigh.

I compiled the ListBusInfo.java file (along with GtfsRealtime.java):

    C:\Pittman\RTD\Java\ListBusInfo>javac.new -cp %CLASS_PATH%;.\com\google\transit\realtime ListBusInfo.java .\com\google\transit\realtime\GtfsRealtime.java

I ran ListBusInfo against the VehiclePosition.pb file:

    C:\Pittman\RTD>java.new -cp %CLASS_PATH%;.\Java\ListBusInfo\com\google\transit\realtime;.\Java\ListBusInfo ListBusInfo VehiclePosition.pb | more
    Descriptor: com.google.protobuf.Descriptors$Descriptor@1b6d3586
    Realtime Version: 1.0
    Incrementality: FULL_DATASET
    Timestamp: Sun Jul 17 23:56:01 MDT 2016
    Unknown header fields:
    Feed has 547 entities:

      Entity ID: 1468821361_1402
      Entity is Vehicle Location:
        vehicle ID: 1402, label: 1402, unknown vehicle fields:
        latitude: 39.77057, longitude: -104.98545, bearing: 175.0, unknown position fields:
        Unknown entity fields:

      Entity ID: 1468821361_1403
      Entity is Vehicle Location:
        vehicle ID: 1403, label: 1403, unknown vehicle fields:
        latitude: 39.7698, longitude: -104.98475, bearing: 226.0, unknown position fields:
        Unknown entity fields:

      Entity ID: 1468821361_1406
      Entity is Vehicle Location:
        vehicle ID: 1406, label: 1406, unknown vehicle fields:
        latitude: 39.738316, longitude: -104.82232, bearing: 0.0, unknown position fields:
        Unknown entity fields:

      Entity ID: 1468821361_1409
      Entity is Vehicle Location:
        vehicle ID: 1409, label: 1409, unknown vehicle fields:
        latitude: 40.016315, longitude: -105.2479, bearing: 65535.0, unknown position fields:
        Unknown entity fields:

    -- More  --

I ran ListBusInfo against the TripUpdate.pb file:

    C:\Pittman\RTD>java.new -cp %CLASS_PATH%;.\Java\ListBusInfo\com\google\transit\realtime;.\Java\ListBusInfo ListBusInfo TripUpdate.pb | more
    Descriptor: com.google.protobuf.Descriptors$Descriptor@1b6d3586
    Realtime Version: 1.0
    Incrementality: FULL_DATASET
    Timestamp: Sun Jul 17 23:55:42 MDT 2016
    Unknown header fields:
    Feed has 70 entities:

      Entity ID: 1468821342_109873632
      Entity is Trip Update:
        trip ID: 109873632, route ID: 0, direction ID: 0, schedule relationship: SCHEDULED, unknown trip fields:
        vehicle ID: 6004, label: 6004, unknown vehicle fields:
        Trip Update has 25 stop time updates:

          stop sequence: 17, stop ID: 26280
          arrival time: Sun Jul 17 23:53:44 MDT 2016, unknown arrival fields:
          departure time: Sun Jul 17 23:54:56 MDT 2016, unknown departure fields:
          schedule relationship: SCHEDULED, unknown stop time update fields:

          stop sequence: 18, stop ID: 14989
          arrival time: Sun Jul 17 23:56:31 MDT 2016, unknown arrival fields:
          departure time: Sun Jul 17 23:56:31 MDT 2016, unknown departure fields:
          schedule relationship: SCHEDULED, unknown stop time update fields:

          stop sequence: 19, stop ID: 14986
          arrival time: Sun Jul 17 23:56:58 MDT 2016, unknown arrival fields:
          departure time: Sun Jul 17 23:56:58 MDT 2016, unknown departure fields:
          schedule relationship: SCHEDULED, unknown stop time update fields:

          stop sequence: 20, stop ID: 14984
          arrival time: Sun Jul 17 23:57:29 MDT 2016, unknown arrival fields:
          departure time: Sun Jul 17 23:57:29 MDT 2016, unknown departure fields:
    -- More  --


The number of uniques routes for which bus locations are being published can be discovered by capturing output to a file (with `java.new -cp %CLASS_PATH%;.\Java\ListBusInfo\com\google\transit\realtime;.\Java\ListBusInfo ListBusInfo -t TripUpdate.pb >VehiclePositionsWithRoutes.txt`, transferring the VehiclePositionsWithRoutes.txt file to a UNIX system, and running the following:

    isd189:/home/pittman/RTD $ grep -i "route ID" VehiclePositionsWithRoutes.txt | sort -u -k6,6 | wc -l
         116
    isd189:/home/pittman/RTD $