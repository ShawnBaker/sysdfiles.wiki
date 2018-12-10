This library provides access to the __systemd configuration files__ through a set of Python classes
that map to those files. The basic file types are:

* files containing a single value:
  * hostname and machine-id
* files containing shell-like variable assignments:
  * machine-id and os-release
* files containing host addresses, names and aliases
  * hosts
* .ini files that allow multiple entries with the same name
	* conf, link, network and unit files
	* automount, device, mount, path, scope, service, slice, socket, swap, target and timer files

See the [Links](Links) page for more information about these files.


The class hierarchy is:

* [HostsFile](HostsFile)
* [HostsLine](HostsLine)
* [IniFile](IniFile)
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
* [IniLine](IniLine)
* [IniProperty](IniProperty)
* [ValueFile](ValueFile)
  * [HostnameFile](HostnameFile)
  * [MachineIdFile](MachineIdFile)
* [VarsFile](VarsFile)
  * [MachineInfoFile](MachineInfoFile)
  * [OSReleaseFile](OSReleaseFile)
* [VarsLine](VarsLine)
