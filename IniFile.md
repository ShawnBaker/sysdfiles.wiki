# IniFile

## Attributes

* self.properties = {name:IniProperty}
* self.file_name = str
* self.lines = [IniLine]
* self.sections = [(IniLine, [IniLine])]

## I/O Methods

* __init__(file_name)
* save(file_name=None)
* print()

## Section Methods

* get_section(section_name)
* add_section(section_name)
* remove_section(section_name)

## Option Methods

* get_option(section_name, option_name)
* set_option(section_name, option_name, values)
* remove_option(section_name, option_name)

## Value Methods

* get_str(section_name, option_name)
* set_str(section_name, option_name, value)
* get_bool(section_name, option_name)
* set_bool(section_name, option_name, value)
* get_int(section_name, option_name)
* set_int(section_name, option_name, value)
* get_list(section_name, option_name, separator=' ')
* set_list(section_name, option_name, value, separator=' ', max_per_line=0)
* get_sec(section_name, option_name)
* set_sec(section_name, option_name, sec)
* get_nb(section_name, option_name)
* set_nb(section_name, option_name, nb)
* get_bps(section_name, option_name)
* set_bps(section_name, option_name, bps)

## Static Methods

* find_option(options, name)
* str_to_sec(time_span)
* sec_to_str(seconds)
* str_to_nb(s)
* nb_to_str(nb)
* str_to_bps(s)
* bps_to_str(bps)

## Properties

* __getattr__(name)
* __setattr__(name, value)
* add_properties(section_name, properties)
