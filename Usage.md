There are two ways to start it, either via the main or by API

## Main

```
D:\github\microsofia\microsofia-boot>d:\java\jdk1.8.0_60\bin\java -jar target\microsofia-boot.jar -h
usage: boot
 -c,--class <classname>   Class that contains the main to run
 -d,--dump                Dumps the dependency graph to the console
 -h,--help                Prints this help
 -s,--settings <arg>      Settings file path. Default is ./settings.xml
 -t,--template            Dumps a dummy example of settings.xml
```

## By API

```
microsofia.boot.launch.MainLauncher launcher=new microsofia.boot.launch.MainLauncher();
launcher.setMainClass("MyClass");
launcher.setArgs(myArguments);
launcher.setSettingsFile(settingsFile);
launcher.launch();
```