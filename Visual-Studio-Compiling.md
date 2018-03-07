Compiling the project is simple, easy to do and requires little knowledge.

**Make sure you have installed the following.**
* Visual Studio 2017
  * .NET Framework (v4.7.02556+)
* Setup Batch File with following properties
  * `copy /y path\vs_project\RPFNoSQL\bin\x64\Release\RPFNoSQL.dll path\vs_project\RPFNoSQL\bin\x64\Release\RPFNoSQL_x64.dll`


**Compile Configuration Options**

**Set** Active solution configuration to **Release**

**Set** Active solution platform to **x64 ~ 64 bit binary**

After configured, process and proceed to Build Release.. Once the 64 bit binary .dll has been compiled and produced, go to your project folder then go to >> **\bin\x64\Release\** where you will find the **RPFNoSQL.dll**

After that run your previously made Batch file and you will then have both RPFNoSQL.dll and RPFNoSQL_x64.dll .. The Batch file will create the suffix needed for ArmA 3 x64 bit to recognise the extension.

Next in your **@RPFNoSQL** folder, stay in the core directory and do not proceed to the addons folder. Within this core folder you will place the **RPFNoSQL.dll** and **RPFNoSQL_x64.dll**

After that make sure you do a final check that your folder structure is as follows:

@RPFNoSQL
* addons
  * RPFNoSQL.pbo
* RPFNoSQL.dll
* RPFNoSQL_x64.dll

If all checks out you will then be final and ready to launch your game!


