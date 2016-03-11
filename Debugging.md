If you're trying to debug Cockatrice, but need to know how to properly log the results, follow the steps below for your proper OS:
- [Linux](https://github.com/Cockatrice/Cockatrice/wiki/Debugging#linux)
- [OS X (Mac)](https://github.com/Cockatrice/Cockatrice/wiki/Debugging#os-x)
- [Windows](https://github.com/Cockatrice/Cockatrice/wiki/Debugging#windows)

___

# Windows

Configuring Visual Studio to allow debugging inside the IDE (GUI)

01. [Follow the Compiling Protobuf instructions](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-protobuf) 

    > Replace all instances of the word `Release` with `Debug` in the various commands.

02. [Follow the Compiling Cockatrice instructions](https://github.com/Cockatrice/Cockatrice/wiki/Compiling-Cockatrice#compiling-cockatrice)

    > Replace all instances of the word `Release` with `Debug` in the various commands.

03. Start Visual Studio and open the Cockatrice.sln project located under C:\Cockatrice\build
04. Choose "Debug" in the Solutions Configurations drop down along the top toolbar.
05. Right click and choose build for the following projects in the solutions explorer along the right:

    > INSTALL

06. Copy all the d.dll files of the folder "C:\Cockatrice\build\Release" to each of the following folders:

    > "C:\Cockatrice\build\cockatrice\Debug", "C:\Cockatrice\build\oracle\Debug", "C:\Cockatrice\build\servatrice\Debug"

You should now be able to execute either the cockatrice application, oracle application, or servatrice application from with in the Visual Studio IDE (GUI) by right clicking on the appropriate solutions explorer project, highlight the debug right click menu option and select the start new instance sub menu item.  

**Note**: If you ever remove the "Debug" sub directories under the build folder paths mentioned above in step 6 you will need to recopy the files to the appropriate locations in order for things to operate properly again.

**Note**: You should now also be able to see debug output inside the Visual Studio output window during the execution of the application.


# OS X
1. Get the location of your `Cockatrice.app` application (usually in `/Applications`)

2. Open `Terminal.app`
* If `Cockatrice.app` is in your `Applications` folder, type ``/Applications/cockatrice.app/Contents/MacOS/cockatrice &> ~/Desktop/Cockatrice.log &``

3. The logs will auto record (to your desktop in this situation) while you use the application and will save once you close `Cockatrice.app`


# Linux
Run cockatrice from the command line and the logs will be generated to stdout; you can redirect them to a file to upload to the bug tracker if you have problems.