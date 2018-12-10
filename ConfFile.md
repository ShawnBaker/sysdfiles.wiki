## Documentation

https://www.freedesktop.org/software/systemd/man/systemd-system.conf.html

## Derived From

* [IniFile](IniFile)

## Properties

* manager
  * manager_capability_bounding_set - list
  * manager_cpu_affinity - list
  * manager_crash_change_vt - bool
  * manager_crash_reboot - bool
  * manager_crash_shell - bool
  * manager_ctrl_alt_del_burst_action
  * manager_default_block_io_accounting - bool
  * manager_default_cpu_accounting - bool
  * manager_default_environment - list
  * manager_default_ip_accounting - bool
  * manager_default_limit_as
  * manager_default_limit_core
  * manager_default_limit_cpu
  * manager_default_limit_data
  * manager_default_limit_fsize
  * manager_default_limit_locks
  * manager_default_limit_mem_lock
  * manager_default_limit_msg_queue
  * manager_default_limit_nice
  * manager_default_limit_no_file
  * manager_default_limit_nproc
  * manager_default_limit_rss
  * manager_default_limit_rt_prio
  * manager_default_limit_rt_time
  * manager_default_limit_sig_pending
  * manager_default_limit_stack
  * manager_default_memory_accounting - bool
  * manager_default_restart_sec - seconds
  * manager_default_standard_error
  * manager_default_standard_output
  * manager_default_start_limit_burst - int
  * manager_default_start_limit_interval_sec - seconds
  * manager_default_tasks_accounting - bool
  * manager_default_tasks_max
  * manager_default_timer_accuracy_sec - seconds
  * manager_default_timeout_start_sec - seconds
  * manager_default_timeout_stop_sec - seconds
  * manager_dump_core - bool
  * manager_join_controllers - list
  * manager_log_color
  * manager_log_level
  * manager_log_location
  * manager_log_target
  * manager_no_new_privileges - bool
  * manager_runtime_watchdog_sec - seconds
  * manager_show_status - bool
  * manager_shutdown_watchdog_sec - seconds
  * manager_system_call_architectures - list
  * manager_timer_slack_nsec - seconds
  * manager_watchdog_device

## Methods

* \_\_init\_\_(file_name='')
