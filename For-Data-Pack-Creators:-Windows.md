_To get started using Data Pack Checker on Windows, follow the steps below. The steps will be describing a specific use case to provide you with the best instructions. If you are familiar with computers and the command line, visit the [general instructions](For-Data-Pack-Creators)._

## A tutorial for using the Data Pack Checker with a Planet Minecraft event
Click to play:  
[![Thumb](https://img.youtube.com/vi/4-rDxpfKXaE/sddefault.jpg)](https://www.youtube.com/watch?v=4-rDxpfKXaE)

## Example steps for using the Data Pack Checker for day-to-day use
1. Go to the [Data Pack Checker Releases](https://github.com/Bertie2011/DataPackChecker/releases)
2. Find the latest release and download `windows-x64.zip` under Assets.
    ![image](https://user-images.githubusercontent.com/44732286/107123529-4794fd00-689e-11eb-8d98-136401418e83.png)
3. Create a `Rules` folder in the same folder as the .exe and download .dll files into it. The files actually contain code to run the rules and in these steps we'll be downloading all .dll files from [the rules repository](https://github.com/Bertie2011/DataPackCheckerRules/releases).
   > **Note that a rule can do anything to your system, so do not download rule files of untrusted sources.**

   ![image](https://user-images.githubusercontent.com/44732286/107123672-1c5edd80-689f-11eb-8d1c-d3dd5d1603ac.png)  
   ![image](https://user-images.githubusercontent.com/44732286/107124829-4cf64580-68a6-11eb-8fdb-0fcfb9227e67.png)  
   ---
   ![image](https://user-images.githubusercontent.com/44732286/107123737-7eb7de00-689f-11eb-801c-87e833d83d11.png)
4. Write a configuration file (e.g. `config.json`). You can find a recommended config using the rules you just downloaded [here](https://github.com/Bertie2011/DataPackCheckerRules/blob/main/RecommendedConfig.json) or read about writing your own [here](For-Data-Pack-Creators).
5. Place the configuration file in the same folder as the data pack you want to check (usually the `datapacks` folder) or the same folder as the Data Pack Checker executable.
6. Run the checker by double clicking the executable to start an interactive session.
   > Run the checker from the command line with the `--help` argument for information on how to modify the behavior of the checker. For example, you can omit interaction by specifying a full path for `-d/--data-pack` or enable/disable repeat behavior with `-t/--life-time`.