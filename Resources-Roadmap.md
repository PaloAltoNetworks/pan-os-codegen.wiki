# Device

- [x] panos_general_settings
- [x] panos_dns_settings
- [x] panos_ntp_settings
---
- [ ] panos_certificate_import (limited to type `local`)
- [ ] panos_certificate_profile
- [ ] panos_ssl_decrypt (allows user to set trust and untrust certificates in /ssl-decrypt settings)
---
- [ ] panos_telemetry
- [ ] panos_email_server_profile
- [ ] panos_http_server_profile
- [ ] panos_snmptrap_server_profile
- [ ] panos_syslog_server_profile
- [ ] panos_tacacs_plus_profile
- [ ] panos_kerberos_profile
- [ ] panos_ldap_profile
- [ ] panos_radius_profile
- [ ] panos_saml_profile
- [ ] panos_local_user_db_group
- [ ] panos_local_user_db_user
- [ ] panos_ssl_decrypt_exclude_certificate_entry
- [ ] panos_ssl_decrypt_trusted_root_ca_entry
- [ ] panos_ssl_tls_service_profile
- [ ] panos_license_api_key
- [ ] panos_licensing

# Network

- [x] panos_ethernet_interface
- [x] panos_interface_management_profile
- [x] panos_virtual_router
- [x] panos_zone
---
- [ ] panos_static_route_ipv4
- [ ] panos_aggregate_interface
- [ ] panos_tunnel_interface
- [ ] panos_vlan_interface
- [ ] panos_layer2_subinterface
- [ ] panos_layer3_subinterface
- [ ] panos_loopback_interface
- [ ] panos_virtual_router_entry
- [ ] panos_vlan
- [ ] panos_vlan_entry
- [ ] panos_zone_entry
- [ ] panos_ipsec_tunnel
- [ ] panos_ipsec_crypto_profile
- [ ] panos_ike_gateway
- [ ] panos_ike_crypto_profile
- [ ] panos_arp
- [ ] panos_redistribution_profile_ipv4
- [ ] panos_ospf
- [ ] panos_ospf_area
- [ ] panos_ospf_area_interface
- [ ] panos_ospf_area_virtual_link
- [ ] panos_ospf_auth_profile
- [ ] panos_ospf_export
- [ ] panos_bgp
- [ ] panos_bgp_aggregate
- [ ] panos_bgp_aggregate_advertise_filter
- [ ] panos_bgp_aggregate_suppress_filter
- [ ] panos_bgp_auth_profile
- [ ] panos_bgp_conditional_adv
- [ ] panos_bgp_conditional_adv_advertise_filter
- [ ] panos_bgp_conditional_adv_non_exist_filter
- [ ] panos_bgp_dampening_profile
- [ ] panos_bgp_export_rule_group
- [ ] panos_bgp_import_rule_group
- [ ] panos_bgp_peer
- [ ] panos_bgp_peer_group
- [ ] panos_bgp_redist_rule
- [ ] panos_gre_tunnel
- [ ] panos_ipsec_tunnel_proxy_id_ipv4
- [ ] panos_monitor_profile
- [ ] panos_bfd_profile
- [ ] panos_globalprotect_ipsec_crypto_profile

# Objects

- [x] panos_service
- [x] panos_service_group
- [x] panos_administrative_tag
- [x] panos_address_group
- [x] panos_ip_tag
- [x] panos_custom_url_category
- [x] panos_address
- [x] panos_addresses
---
- [ ] panos_anti_spyware_security_profile
- [ ] panos_antivirus_security_profile
- [ ] panos_url_filtering_security_profile
- [ ] panos_vulnerability_security_profile
- [ ] panos_security_profile_group
---
- [ ] panos_dag_tags (related to panos_ip_tag)
- [ ] panos_user_tag
- [ ] panos_userid_login (discuss naming of this resource)
- [ ] panos_edl
- [ ] panos_application_group
- [ ] panos_application_object
- [ ] panos_application_signature
- [ ] panos_dynamic_user_group
- [ ] panos_authentication_profile
- [ ] panos_custom_data_pattern_object
- [ ] panos_custom_url_category_entry
- [ ] panos_data_filtering_security_profile
- [ ] panos_dos_protection_profile
- [ ] panos_log_forwarding_profile
- [ ] panos_file_blocking_security_profile
- [ ] panos_wildfire_analysis_security_profile

# Policy

- [x] panos_security_policy (This will manage the entire policy, will get ride of any existing ones not managed by Terraform)
- [x] panos_security_policy_rules (This will manage N number of rules within the policy)
---
- [x] panos_nat_policy
- [x] panos_nat_policy_rules
- [ ] panos_decryption_policy
- [ ] panos_decryption_policy_rules
---
- [ ] panos_pbf_policy
- [ ] panos_pbf_policy_rules


# Panorama

- [x] panos_device_group
- [x] panos_device_group_parent
- [x] panos_template
- [x] panos_template_stack
- [x] panos_template_variable
---
- [ ] panos_template_entry
- [ ] panos_device_group_entry
- [ ] panos_template_stack_entry
- [ ] panos_vm_auth_key


# Plugins
---
- [ ] [panos_aws_cloudngfw](https://docs.paloaltonetworks.com/plugins/vm-series-and-panorama-plugins-release-notes/panorama-plugin-for-aws/aws-plugin-200) (Scope to be discussed)
---
- [ ] panos_vm_information_source
- [ ] panos_aws_cloud_watch
