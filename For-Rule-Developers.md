In order to make new rules follow the steps below.

### Setup & Creating Rules
1. Create a new .NET Core Class Library project (and solution) in Visual Studio.
   > Each project will end up being a .dll file, so use multiple projects to avoid creating one big .dll file. That way users can pick their rules a little more precise and not waste time on loading rules they don't want.
2. Download the [Shared.dll and Shared.xml files](https://github.com/Bertie2011/DataPackChecker/releases) and place them in the solution folder.
3. Right click `Project` > `Add` > `Reference...` > `Browse...` and select the .dll file.
   > A relative path is saved, so collaboration isn't a problem.

   > The .xml file will be detected automatically if it's in the same folder as the .dll file.
4. Create classes subclassing from `CheckerRule`.
   > Besides required overriding of abstract members, there are also virtual members you might want to explore and override.

   > Note that each rule is executed in its own thread, so your code **must be thread-safe**. As a rule of thumb, your rule should be stateless. This means that your rule does not save any data and one run cannot be influenced by another run.

   > The **identifier** that users will specify in their configuration consists of the fully qualified class name (`This.Is.The.Namespace.Rule1`).

### Running
1. Create a new gitignored folder or symbolic link to an existing folder in the solution folder. Use this folder to store and access a download of the [Data Pack Checker](https://github.com/Bertie2011/DataPackChecker/releases). This folder will later be referred to as **`<DPC>`**.
2. Go to `Project` > `Properties` > `Build Events` > `Post-build event command line`, enter the following commands and make it only run if project output is updated:
    ```Batchfile
    xcopy "$(TargetDir)\$(TargetName).dll" "..\<DPC>\Rules" /Y /D /I
    ```
    > Note: The $(var) syntax is supported by Visual Studio and will work as-is. Only replace the `<DPC>`.
3. Create a data pack and a config file to test your rule, see [For Data Pack Creators](For-Data-Pack-Creators).
4. Go to `Project` > `Properties` > `Debug` and configure as follows:
    * Select `Executable` in the `Launch` dropdown.
    * Specify `..\<DPC>\<executable>` in `Executable`
    * Specify `..\<DPC>` in `Working directory`
    * Specify `-f ..\Arguments.txt` in `Application arguments`.
   > It is important to enter **relative paths**, since it will end up in version control and should work for any developer.
5. Create a gitignored `Arguments.txt` file in the parent directory of `<DPC>`, which should be the solution folder. The arguments (single line) will be passed to the executable. A couple examples:
    ```Batchfile
    -o -l
    -o -i <identifier>
    -o -d "datapack" -c "config.json"
    ```
    > Do not forget the **`-o/--keep-open`** switch. It keeps the process running after finishing, allowing you to see the results.  

### Publish & Update
- To publish, simply share the .dll files belonging to the projects in the `<DPC>/Rules` folder after **building on Release**.
- To update to a new version of Data Pack Checker, simply overwrite the Shared.dll and Shared.xml files with a new version, fix any warnings/errors and re-publish.
