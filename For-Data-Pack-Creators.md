_If you want to check your data pack with the Data Pack checker, follow the steps below. If you are unfamiliar with computers or the command line, view the step-by-step guide for [windows](./For-Data-Pack-Creators:-Windows)._

1. Download the [Data Pack Checker](https://github.com/Bertie2011/DataPackChecker/releases)
2. Download .dll files, which contain the actual rules. Place them in a `Rules` folder in the same folder as the executable.
   > **Note that a rule can do anything to your system, so do not download rule files of untrusted sources**.

   > Communities, moderators or event organizers might specify which rules to use. If not, try the [rules repository](https://github.com/Bertie2011/DataPackCheckerRules) by the author of Data Pack Checker for recommended basic rules and a configuration file.
3. If you didn't get given a configuration file or want to make your own:
    1. Read up on which rules are available by opening up a Console/Terminal window and running the software with the `--rule-list` (`-l`) and `--rule-info <identifier>` (`-i`) options.
    2. Create a config file (JSON), looking like this:
    ```JSON
    [
        {
            "rule": "com.namespace.RuleClass (= identifier)",
            "config": {
                "first": "If a rule has no config, you can omit the config key.",
                "second": "The JSON structure is rule specific, use the rule info option for more information."
            }
        },
        {
            "...": "..."
        }
    ]
    ```
4. Place the configuration file in the same folder as the data pack you want to check (usually the `datapacks` folder) or the same folder as the Data Pack Checker executable.
5. Run the checker by double clicking the executable to start an interactive session.
    > Run the checker from the command line with the `--help` argument for information on how to modify the behavior of the checker. For example, you can omit interaction by specifying a full path for `-d/--data-pack` or enable/disable repeat behavior with `-t/--life-time`.