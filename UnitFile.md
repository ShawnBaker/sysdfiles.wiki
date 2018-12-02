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
  * replace __<section>__ below with __mount__, __service__, __socket__ or __swap__ depending on the type of file being accessed
  * <section>_ambient_capabilities - list ' ' 3
  * <section>_app_armor_profile
  * <section>_bind_paths - list ' ' 3
  * <section>_bind_read_only_paths - list ' ' 3
  * <section>_cache_directory - list
  * <section>_cache_directory_mode - mode
  * <section>_capability_bounding_set - list ' ' 3
  * <section>_configuration_directory - list
  * <section>_configuration_directory_mode - mode
  * <section>_cpu_affinity
  * <section>_cpu_scheduling_policy
  * <section>_cpu_scheduling_priority - int
  * <section>_cpu_scheduling_reset_on_fork - bool
  * <section>_dynamic_user - bool
  * <section>_environment - list ' ' 5
  * <section>_environment_file - list ' ' 1
  * <section>_group
  * <section>_ignore_sig_pipe - bool
  * <section>_inaccessible_paths - list ' ' 3
  * <section>_io_scheduling_class - int
  * <section>_io_scheduling_priority - int
  * <section>_keyring_mode
  * <section>_limit_as
  * <section>_limit_core
  * <section>_limit_cpu
  * <section>_limit_data
  * <section>_limit_fsize
  * <section>_limit_locks
  * <section>_limit_mem_lock
  * <section>_limit_msg_queue
  * <section>_limit_nice
  * <section>_limit_no_file
  * <section>_limit_nproc
  * <section>_limit_rss
  * <section>_limit_rt_prio
  * <section>_limit_rt_time
  * <section>_limit_sig_pending
  * <section>_limit_stack
  * <section>_lock_personality - bool
  * <section>_log_extra_fields - list ' ' 1
  * <section>_log_level_max
  * <section>_logs_directory - list
  * <section>_logs_directory_mode - mode
  * <section>_memory_deny_write_<section>ute - bool
  * <section>_mount_api_vfs - bool
  * <section>_mount_flags
  * <section>_nice - int
  * <section>_no_new_privileges - bool
  * <section>_oom_score_adjust - int
  * <section>_pam_name
  * <section>_pass_environment - list ' ' 5
  * <section>_personality
  * <section>_private_devices - bool
  * <section>_private_mounts - bool
  * <section>_private_network - bool
  * <section>_private_tmp - bool
  * <section>_private_users - bool
  * <section>_protect_control_groups - bool
  * <section>_protect_home
  * <section>_protect_kernel_modules - bool
  * <section>_protect_kernel_tunables - bool
  * <section>_protect_system
  * <section>_read_only_paths - list ' ' 3
  * <section>_read_write_paths - list ' ' 3
  * <section>_remove_ipc - bool
  * <section>_restrict_address_families - list ' ' 3
  * <section>_restrict_namespaces
  * <section>_restrict_realtime - bool
  * <section>_root_directory
  * <section>_root_image
  * <section>_runtime_directory - list
  * <section>_runtime_directory_mode - mode
  * <section>_runtime_directory_preserve
  * <section>_se_linux_context
  * <section>_secure_bits - list ' ' 3
  * <section>_smack_process_label
  * <section>_standard_error
  * <section>_standard_input
  * <section>_standard_input_data
  * <section>_standard_input_text
  * <section>_standard_output
  * <section>_state_directory - list
  * <section>_state_directory_mode - mode
  * <section>_supplementary_groups - list ' ' 3
  * <section>_syslog_facility
  * <section>_syslog_identifier
  * <section>_syslog_level
  * <section>_syslog_level_prefix - bool
  * <section>_system_call_architectures - list
  * <section>_system_call_error_number
  * <section>_system_call_filter - list ' ' 3
  * <section>_temporary_file_system - list ' ' 3
  * <section>_timer_slack_nsec - seconds
  * <section>_tty_path
  * <section>_tty_reset - bool
  * <section>_tty_v_hangup - bool
  * <section>_tty_vt_disallocate - bool
  * <section>_umask
  * <section>_unset_environment - list ' ' 5
  * <section>_user
  * <section>_utmp_identifier
  * <section>_utmp_mode
  * <section>_working_directory
* add_kill_properties(section_name='')
  * replace __<section>__ below with __mount__, __service__, __socket__ or __swap__ depending on the type of file being accessed
  * <section>_kill_mode
  * <section>_kill_signal
  * <section>_send_sig_hup - bool
  * <section>_send_sig_kill - bool
* add_resource_control_properties(section_name='')
  * replace __<section>__ below with __mount__, __scope__, __service__, __slice__, __socket__ or __swap__ depending on the type of file being accessed
  * \<section_name\>_block_io_accounting - bool
  * \<section_name\>_block_io_device_weight - list '' 1
  * \<section_name\>_block_io_read_bandwidth - list '' 1
  * \<section_name\>_block_io_weight - int
  * \<section_name\>_block_io_write_bandwidth - list '' 1
  * \<section_name\>_cpu_accounting - bool
  * \<section_name\>_cpu_quota
  * \<section_name\>_cpu_shares - int
  * \<section_name\>_cpu_weight - int
  * \<section_name\>_delegate
  * \<section_name\>_device_allow
  * \<section_name\>_device_policy
  * \<section_name\>_io_accounting - bool
  * \<section_name\>_io_device_weight - list '' 1
  * \<section_name\>_io_read_bandwidth_max - list '' 1
  * \<section_name\>_io_read_iops_max - list '' 1
  * \<section_name\>_io_weight - int
  * \<section_name\>_io_write_bandwidth_max - list '' 1
  * \<section_name\>_io_write_iops_max - list '' 1
  * \<section_name\>_ip_accounting - bool
  * \<section_name\>_ip_address_allow - list ' ' 5
  * \<section_name\>_ip_address_deny - list ' ' 5
  * \<section_name\>_memory_accounting - bool
  * \<section_name\>_memory_high - bytes
  * \<section_name\>_memory_limit - bytes
  * \<section_name\>_memory_low - bytes
  * \<section_name\>_memory_max - bytes
  * \<section_name\>_memory_swap_max - bytes
  * \<section_name\>_slice
  * \<section_name\>_startup_block_io_weight - int
  * \<section_name\>_startup_cpu_shares - int
  * \<section_name\>_startup_cpu_weight - int
  * \<section_name\>_startup_io_weight - int
  * \<section_name\>_tasks_accounting - bool
  * \<section_name\>_tasks_max
