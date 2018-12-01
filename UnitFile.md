## Derived From

* [IniFile](IniFile)

## Properties

* unit_after - 'l'
* unit_allow_isolate - 'b'
* unit_assert_ac_power - 'b'
* unit_assert_architecture
* unit_assert_capability
* unit_assert_control_group_controller
* unit_assert_directory_not_empty
* unit_assert_file_not_empty
* unit_assert_file_is_executable
* unit_assert_first_boot - 'b'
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
* unit_before - 'l'
* unit_binds_to - 'l'
* unit_collect_mode
* unit_condition_ac_power - 'b'
* unit_condition_architecture
* unit_condition_capability
* unit_condition_control_group_controller
* unit_condition_directory_not_empty
* unit_condition_file_is_executable
* unit_condition_file_not_empty
* unit_condition_first_boot - 'b'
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
* unit_conflicts - 'l'
* unit_default_dependencies - 'b'
* unit_description
* unit_documentation - 'l'
* unit_failure_action
* unit_ignore_on_isolate - 'b'
* unit_job_running_timeout_sec - 'ns'
* unit_job_timeout_sec - 'ns'
* unit_job_timeout_action
* unit_job_timeout_reboot_argument
* unit_joins_namespace_of - 'l'
* unit_on_failure - 'l
* unit_on_failure_job_mode
* unit_part_of - 'l'
* unit_propagates_reload_to - 'l'
* unit_reboot_argument
* unit_refuse_manual_start - 'b'
* unit_refuse_manual_stop - 'b'
* unit_reload_propagated_from - 'l'
* unit_requires - 'l'
* unit_requires_mounts_for - 'l'
* unit_requisite - 'l'
* unit_source_path
* unit_start_limit_action
* unit_start_limit_burst - 'i'
* unit_start_limit_interval_sec - 'ns'
* unit_stop_when_unneeded - 'b'
* unit_success_action
* unit_wants - 'l'

* install_alias - 'l'
* install_also - 'l'
* install_default_instance
* install_required_by - 'l'
* install_wanted_by - 'l'

## Methods

* \_\_init\_\_(file_name='')
* add_exec_properties(section_name='')
* add_kill_properties(section_name='')
* add_resource_control_properties(section_name='')
