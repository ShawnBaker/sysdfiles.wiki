## Derived From

* [IniFile](IniFile)

## Properties

* match
  * match_architecture
  * match_driver - 'l'
  * match_host
  * match_kernel_command_line
  * match_kernel_version
  * match_mac_address - 'l', ' ', 3
  * match_name - 'l'
  * match_path - 'l'
  * match_type - 'l'
  * match_virtualization
* link
  * link_all_multicast - 'b'
  * link_arp - 'b'
  * link_mac_address
  * link_mtu_bytes - 'nb'
  * link_multicast - 'b'
  * link_required_for_online - 'b'
  * link_unmanaged - 'b'
* network
  * network_active_slave - 'b'
  * network_address - 'l', ' ', 3
  * network_bind_carrier - 'l'
  * network_bond
  * network_bridge
  * network_configure_without_carrier - 'b'
  * network_description
  * network_dhcp
  * network_dhcp_server - 'b'
  * network_emit_lldp
  * network_dns - 'l', ' ', 1
  * network_dns_over_tls
  * network_dnssec
  * network_dnssec_negative_trust_anchors - 'l'
  * network_domains - 'l'
  * network_gateway - 'l', ' ', 1
  * network_link_local_addressing
  * network_ip_forward
  * network_ip_masquerade - 'b'
  * network_ipv4_ll_route - 'b'
  * network_ipv4_proxy_arp - 'b'
  * network_ipv6_accept_ra - 'b'
  * network_ipv6_duplicate_address_detection
  * network_ipv6_hop_limit - 'i'
  * network_ipv6_mtu - 'nb'
  * network_ipv6_prefix_delegation
  * network_ipv6_privacy_extensions
  * network_ipv6_proxy_ndp - 'b'
  * network_ipv6_proxy_ndp_address
  * network_ipv6_token
  * network_lldp
  * network_llmnr
  * network_mac_vlan - 'l'
  * network_multicast_dns
  * network_ntp - 'l'
  * network_primary_slave - 'b'
  * network_tunnel - 'l'
  * network_vlan - 'l'
  * network_vrf
  * network_vxlan - 'l'
* address
  * address_auto_join - 'b'
  * address_address
  * address_broadcast
  * address_duplicate_address_detection - 'b'
  * address_home_address - 'b'
  * address_label
  * address_manage_temporary_address - 'b'
  * address_peer
  * address_preferred_lifetime
  * address_prefix_route - 'b'
  * address_scope
* ipv6_address_label
  * ipv6_address_label_label
  * ipv6_address_label_prefix
* routing_policy_rule_firewall
  * routing_policy_rule_firewall_mark - 'i'
  * routing_policy_rule_from
  * routing_policy_rule_incoming_interface
  * routing_policy_rule_outgoing_interface
  * routing_policy_rule_priority - 'i'
  * routing_policy_rule_table - 'i'
  * routing_policy_rule_to
  * routing_policy_rule_type_of_service - 'i'
* route
  * route_destination
  * route_gateway - 'l', ' ', 1
  * route_gateway_onlink - 'b'
  * route_initial_advertised_receive_window - 'i'
  * route_initial_congestion_window - 'i'
  * route_ipv6_preference
  * route_metric - 'i'
  * route_mtu - 'nb'
  * route_preferred_source
  * route_protocol - 'i'
  * route_quick_ack - 'b'
  * route_scope
  * route_source
  * route_table - 'i'
  * route_type
* dhcp
  * dhcp_anonymize - 'b'
  * dhcp_client_id
  * dhcp_critical_connection - 'b'
  * dhcp_duid_raw_data
  * dhcp_duid_type
  * dhcp_host_name
  * dhcp_iad - 'i'
  * dhcp_listen_port - 'i'
  * dhcp_rapid_commit - 'b'
  * dhcp_request_broadcast - 'b'
  * dhcp_route_metric - 'i'
  * dhcp_route_table - 'i'
  * dhcp_send_host_name - 'b'
  * dhcp_use_dns - 'b'
  * dhcp_use_domains
  * dhcp_use_host_name - 'b'
  * dhcp_use_mtu - 'b'
  * dhcp_use_ntp - 'b'
  * dhcp_use_routes - 'b'
  * dhcp_use_timezone - 'b'
  * dhcp_user_class - 'l'
  * dhcp_vendor_class_id
* ipv6_accept_ra_route
  * ipv6_accept_ra_route_table - 'i'
  * ipv6_accept_ra_use_domains
  * ipv6_accept_ra_use_dns - 'b'
* dhcp_server
  * dhcp_server_default_lease_time_sec - 'ns'
  * dhcp_server_dns - 'l'
  * dhcp_server_emit_dns - 'b'
  * dhcp_server_emit_ntp - 'b'
  * dhcp_server_emit_router - 'b'
  * dhcp_server_emit_time_zone - 'b'
  * dhcp_server_max_lease_time_sec - 'ns'
  * dhcp_server_ntp - 'l'
  * dhcp_server_pool_offset - 'i'
  * dhcp_server_pool_size - 'i'
  * dhcp_server_router - 'l'
  * dhcp_server_time_zone
* ipv6_prefix_delegation
  * ipv6_prefix_delegation_emit_dns - 'b'
  * ipv6_prefix_delegation_emit_domains - 'b'
  * ipv6_prefix_delegation_dns - 'l'
  * ipv6_prefix_delegation_dns_lifetime_sec - 'ns'
  * ipv6_prefix_delegation_domains - 'l'
  * ipv6_prefix_delegation_managed - 'b'
  * ipv6_prefix_delegation_other_info - 'b'
  * ipv6_prefix_delegation_router_lifetime_sec - 'ns'
  * ipv6_prefix_delegation_router_preference'
* ipv6_prefix
  * ipv6_prefix_address_auto_configuration - 'b'
  * ipv6_prefix_on_link - 'b'
  * ipv6_prefix_preferred_lifetime_sec - 'ns'
  * ipv6_prefix_prefix
  * ipv6_prefix_valid_lifetime_sec - 'ns'
* bridge
  * bridge_allow_port_to_be_root - 'b'
  * bridge_cost - 'i'
  * bridge_fast_leave - 'b'
  * bridge_hair_pin - 'b'
  * bridge_priority - 'i'
  * bridge_unicast_flood - 'b'
  * bridge_use_bpdu - 'b'
* bridge_fdb
  * bridge_fdb_mac_address - 'l'
  * bridge_fdb_vlan_id'
* can
  * can_bit_rate - 'bps'
  * can_sample_point
  * can_restart_sec - 'ns'
* bridge_vlan
  * bridge_vlan_vlan
  * bridge_vlan_egress_untagged
  * bridge_vlan_pv_id

## Methods

* \_\_init\_\_(file_name)
