.. :changelog:

Release History
===============
0.1.3
++++++
* `meta-diff`: skip unchanged NaN values in `default` and `aaz_default` while still reporting changes to other parameters. (#567)
* `meta-diff`: compare `aaz_sub_args`. A removed field, a field that becomes required or loses an option, and a new required field under an existing parent are breaking changes. Enum value and type changes are warnings. Metadata without `aaz_sub_args` is not compared.

0.1.2
++++++
* Allow Requests 2.x updates without restricting installations to the 2.32 patch line.

0.1.1
++++++
* Bump `deepDiff` to 8.6.1

0.1.0
++++++
* Enable meta-diff with `module_name` excluded

0.0.9
++++++
* Use dynamic metadata whitelist

0.0.8
++++++
* Set `deepDiff` un-breaking version

0.0.7
++++++
* Remove unnecessary debug logs for meta comparison

0.0.6
++++++
* Add diff support for deprecate_info in subgroup, cmd, parameters and options

0.0.5
++++++
* Add `DiffLevel` to meta comparison
* Downgrade change level according to warn list

0.0.4
++++++
* Add meta change parameter update warn list

0.0.3
++++++
* Add prop value for parameter add/remove property
* Remove type add break justification

0.0.2
++++++
* Change time consuming into info log level
* Adjust pkg name according to https://peps.python.org/pep-0008/#package-and-module-names

0.0.1
++++++
* Initial release
