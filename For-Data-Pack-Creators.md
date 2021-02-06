If you want to check your data pack with the Data Pack checker, follow the steps below. If you are unfamiliar with computers or the command line, view the step-by-step guide for [windows](./For-Data-Pack-Creators:-Windows).

1. Download the [Data Pack Checker](https://github.com/Bertie2011/DataPackChecker/releases)
2. Download .dll files, which contain the actual rules. Place them in a `Rules` folder in the same folder as the executable.
   > **Note that a rule can do anything to your system, so do not download rule files of untrusted sources**.

   > Try the [rules repository](https://github.com/Bertie2011/DataPackCheckerRules) by the author of Data Pack Checker for recommended basic rules and a configuration file.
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
4. Run the checker with `--data-pack "<path to pack>"` (`-d`) and `--config "<path to config>"` (`-c`).
    > It's recommended to place those parameters in a text file and start the software with `--arguments-file "<relative path to file>"` (`-f`). That way your parameters can be saved for the next time you want to launch the program.