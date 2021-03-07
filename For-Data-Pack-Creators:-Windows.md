To get started using Data Pack Checker on Windows, follow the steps below. The steps will be describing a specific use case to provide you with the best instructions. If you are familiar with computers and the command line, visit the [general instructions](For-Data-Pack-Creators).
1. Go to the [Data Pack Checker Releases](https://github.com/Bertie2011/DataPackChecker/releases)
2. Find the latest release and download `windows-x64.zip` under Assets.
    ![image](https://user-images.githubusercontent.com/44732286/107123529-4794fd00-689e-11eb-8d98-136401418e83.png)
3. Create a `Rules` folder in the same folder as the .exe and download .dll files into it. The files actually contain code to run the rules and in these steps we'll download all .dll files from [the rules repository](https://github.com/Bertie2011/DataPackCheckerRules/releases).
   > **Note that a rule can do anything to your system, so do not download rule files of untrusted sources.**

   ![image](https://user-images.githubusercontent.com/44732286/107123672-1c5edd80-689f-11eb-8d1c-d3dd5d1603ac.png)  
   ![image](https://user-images.githubusercontent.com/44732286/107124829-4cf64580-68a6-11eb-8fdb-0fcfb9227e67.png)  
   ---
   ![image](https://user-images.githubusercontent.com/44732286/107123737-7eb7de00-689f-11eb-801c-87e833d83d11.png)
4. Write a configuration file (e.g. `config.json`). You can find a recommended config using the rules you just downloaded [here](https://github.com/Bertie2011/DataPackCheckerRules/blob/main/RecommendedConfig.json) or read about writing your own [here](For-Data-Pack-Creators).
5. Now open another explorer window and navigate to the data pack you want to check.
6. Click the empty space at the end of the path and copy it.  
    ![image](https://user-images.githubusercontent.com/44732286/107124771-128ca880-68a6-11eb-8eda-da4561fc1ce5.png)
7. Now back in the data pack checker folder, create a text file (e.g. `arguments.txt`) with the command line arguments. Example:
    ```batchfile
    --data-pack "C:\Users\<USER>\AppData\Roaming\.minecraft\saves\world\datapacks\my_datapack" --config "config.json"
    ```
    > You can use the shorter -d and -c as well.
8. In the explorer window, click `File (top left)` and then `Open Windows PowerShell`.  
    ![image](https://user-images.githubusercontent.com/44732286/107124630-5501b580-68a5-11eb-8f0a-b11d4fccce15.png)
9. Run the checker with `DataPackChecker.exe --arguments-file arguments.txt`. You can use the shorter `-f` as well.