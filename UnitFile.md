## Derived From

* [IniFile](IniFile)

## Properties

* unit
  * unit_after - list ' ' 3
  * unit_allow_isolate - bool
  * unit_assert_ac_power - bool
  * unit_assert_architecture
  * unit_assert_capability
  * unit_assert_control_group_controller
  * unit_assert_directory_not_empty
  * unit_assert_file_not_empty
  * unit_assert_file_is_executable
  * unit_assert_first_boot - bool
  * unit_assert_group
  * unit_assert_host
  * unit_assert_kernel_command_line
  * unit_assert_kernel_version
  * unit_assert_needs_update
  * unit_assert_path_exists
  * unit_assert_path_exists_glob
  * unit_assert_path_is_directory
  * unit_assert_path_is_mount_point
  * unit_assert_path_is_read_write
  * unit_assert_path_is_symbolic_link
  * unit_assert_security
  * unit_assert_virtualization
  * unit_assert_user
  * unit_before - list ' ' 3
  * unit_binds_to - list ' ' 3
  * unit_collect_mode
  * unit_condition_ac_power - bool
  * unit_condition_architecture
  * unit_condition_capability
  * unit_condition_control_group_controller - list
  * unit_condition_directory_not_empty
  * unit_condition_file_is_executable
  * unit_condition_file_not_empty
  * unit_condition_first_boot - bool
  * unit_condition_group
  * unit_condition_host
  * unit_condition_kernel_command_line
  * unit_condition_kernel_version
  * unit_condition_needs_update
  * unit_condition_path_exists
  * unit_condition_path_exists_glob
  * unit_condition_path_is_directory
  * unit_condition_path_is_mount_point
  * unit_condition_path_is_symbolic_link
  * unit_condition_path_is_read_write
  * unit_condition_security
  * unit_condition_user
  * unit_condition_virtualization
  * unit_conflicts - list ' ' 3
  * unit_default_dependencies - bool
  * unit_description
  * unit_documentation - list ' ' 1
  * unit_failure_action
  * unit_ignore_on_isolate - bool
  * unit_job_running_timeout_sec - seconds
  * unit_job_timeout_sec - seconds
  * unit_job_timeout_action
  * unit_job_timeout_reboot_argument
  * unit_joins_namespace_of - list ' ' 3
  * unit_on_failure - list ' ' 3
  * unit_on_failure_job_mode
  * unit_part_of - list ' ' 3
  * unit_propagates_reload_to - list ' ' 3
  * unit_reboot_argument
  * unit_refuse_manual_start - bool
  * unit_refuse_manual_stop - bool
  * unit_reload_propagated_from - list ' ' 3
  * unit_requires - list ' ' 3
  * unit_requires_mounts_for - list
  * unit_requisite - list ' ' 3
  * unit_source_path
  * unit_start_limit_action
  * unit_start_limit_burst - int
  * unit_start_limit_interval_sec - seconds
  * unit_stop_when_unneeded - bool
  * unit_success_action
  * unit_wants - list ' ' 3
* install
  * install_alias - list ' ' 3
  * install_also - list ' ' 3
  * install_default_instance
  * install_required_by - list ' ' 3
  * install_wanted_by - list ' ' 3

## Methods

* \_\_init\_\_(file_name='')
* add_exec_properties(section_name='')
* add_kill_properties(section_name='')
* add_resource_control_properties(section_name='')
