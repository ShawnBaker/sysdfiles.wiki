## Description

Describes a property as used within [IniFile](IniFile).

## Variables

* section_name - str
* option_name - str
* type - str
  * 'i' - int
  * 'b' - bool (yes, true, 1, no, false, 0)
  * 'l' - list
  * 'ns' - number of seconds (ex. '1d 3h 23m 42s')
  * 'nb' - number of bytes (1024 based K, M, G)
  * 'bps' - bits per second (1000 based K, M, G)
  * '', 'str' - string
  * other - string
* separator - str
* max_per_line - int

## Methods

* \_\_init\_\_(section_name, option_name, option_type)
