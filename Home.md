# Overview

This library provides access to the __systemd configuration files__ through a set of Python classes
that map to the files. With the exception of the __hosts__ file, all of the files are essentially
[.ini files](https://www.freedesktop.org/software/systemd/man/systemd.syntax.html) that allow multiple
entries with the same name. All of the file values (properties) are derived from the documentation at
[freedesktop.org](https://www.freedesktop.org).

The class hierarchy is:

* [HostsFile](HostsFile), [HostsLine](HostsLine)
* [IniFile](IniFile), [IniLine](IniLine), [IniProperty](IniProperty)
  * [ConfFile](ConfFile)
  * [LinkFile](LinkFile)
  * [NetworkFile](NetworkFile)
  * [UnitFile](UnitFile)
    * [AutomountFile](AutomountFile)
    * [DeviceFile](DeviceFile)
    * [MountFile](MountFile)
    * [PathFile](PathFile)
    * [ScopeFile](ScopeFile)
    * [ServiceFile](ServiceFile)
    * [SliceFile](SliceFile)
    * [SocketFile](SocketFile)
    * [SwapFile](SwapFile)
    * [TargetFile](TargetFile)
    * [TimerFile](TimerFile)
