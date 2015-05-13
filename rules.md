The **rules** function imports one or more [custom rules](Custom_Rules) into a project.

```lua
rules { "rule_names" }
```

If a project includes multiple calls to **rules** the lists are concatenated, in the order in which they appear in the script.

### Parameters ###

*rule_names* specifies a list of one or more names of custom rules, which must be defined elsewhere in the project scripts.

### Applies To ###

Solutions, projects.

### See Also ###

* [Custom Rules](Custom_Rules)
* [rule](rule)
