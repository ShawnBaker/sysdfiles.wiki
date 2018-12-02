## Description

Describes a property within an [IniFile](IniFile).

## Variables

* section_name - str
* option_name - str
* type - str
  * __i__ - int
  * __b__ - bool (yes, true, 1, no, false, 0)
  * __l__ - list
  * __ns__ - number of seconds (ex. '1d 3h 23m 42s')
  * __nb__ - number of bytes (1024 based K, M, G, T, P, E)
  * __bps__ - bits per second (1000 based K, M, G)
  * __str__ - string
  * __other__ - string
* separator - str
* max_per_line - int

## Methods

* \_\_init\_\_(section_name, option_name, option_type)
