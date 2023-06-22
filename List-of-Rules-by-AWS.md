
Up to date on 16-Jun-2023

| Name | Description |
| --- | --- |
| ecc-aws-002-ensure_mfa_is_enabled_for_all_iam_users_with_console_password | Multi-factor authentication (MFA) is not enabled for all IAM users that have console password |
| ecc-aws-013-ensure_access_keys_are_rotated_every_90_days | Access keys are not rotated every 90 days or less |
| ecc-aws-033-ensure_vpc_flow_logging_enabled_for_every_vpc | VPC flow logging is not enabled in all VPCs |
| ecc-aws-082-rds_retention_backup_is_at_least_7_days | RDS retention policy is less than 7 days |
| ecc-aws-083-rds_high-availability_zone | RDS instances do not have multi-availability zone enabled |
| ecc-aws-086_iam_ssl_or_tls_certificates_expire_in_one_month | SSL/TLS certificates expire in less than a month |
| ecc-aws-087_iam_ssl_or_tls_certificates_expire_in_one_week | SSL/TLS certificates expire in less than a week |
| ecc-aws-090-use_secure_ciphers_in_cloudfront_distribution | Cloudfront Distribution uses weak ciphers |
| ecc-aws-092-remove_weak_ciphers_for_clb | Classic Load Balancer uses weak ciphers |
| ecc-aws-093-clb_uses_https | Classic Load Balancer listeners are not blocking connection requests over http |
| ecc-aws-094-ensure_mfa_is_enabled_for_the_root_account | Virtual MFA is not enabled for the "root" account |
| ecc-aws-095-ensure_hardware_mfa_is_enabled_for_root_account | Hardware MFA is not enabled for the 'root' account |
| ecc-aws-096-credentials_unused_for_45_days | Credentials unused for 45 days or more are not disabled |
| ecc-aws-097-iam_users_receive_permissions_only_through_groups | IAM Users receive permissions not only through groups |
| ecc-aws-098-iam_password_policy_password_reuse | IAM password policy does not prevent password reuse |
| ecc-aws-099-instance_without_any_tag | Instances without any tags |
| ecc-aws-101-clb_access_logging_disabled | Classic Load Balancer Access Logging is disabled  |
| ecc-aws-102-ensures_sqs_encryption_is_enabled | SQS encryption is disabled |
| ecc-aws-103-instance_without_termination_protection | Instances without termination protection |
| ecc-aws-105-rds_instance_with_no_backups | RDS instances without automated backups |
| ecc-aws-109-prevent_0-65535_ingress_and_all | Security groups do not prevent all incoming traffic from 0-65535 |
| ecc-aws-110-security_group_ingress_is_restricted_traffic_to_dns_port_53 | Security group rule allows internet traffic to DNS port (53) |
| ecc-aws-111-security_group_ingress_is_restricted_traffic_to_ftp_port_21 | Security group rule allows internet traffic to FTP port (21) |
| ecc-aws-112-security_group_ingress_is_restricted_traffic_to_http_port_80 | Security group rule allows internet traffic to HTTP port (80) |
| ecc-aws-113-security_group_ingress_is_restricted_traffic_to_microsoft_ds_port_445 | Security group rule allows internet traffic to Microsoft-DS port (445) |
| ecc-aws-114-security_group_ingress_is_restricted_traffic_to_mongodb_port_27017 | Security group rule allows internet traffic to MongoDB port (27017) |
| ecc-aws-115-security_group_ingress_is_restricted_traffic_to_mysql_db_port_3306 | Security group rule allows internet traffic to MySQL DB port (3306) |
| ecc-aws-116-security_group_ingress_is_restricted_traffic_to_netbios_ssn_port_139 | Security group rule allows internet traffic to NetBIOS-SSN port (139) |
| ecc-aws-117-security_group_ingress_is_restricted_traffic_to_oracle_db_port_1521 | Security group rule allows internet traffic to Oracle DB port (1521) |
| ecc-aws-118-security_group_ingress_is_restricted_traffic_to_pop3_port_110 | Security group rule allows internet traffic to POP3 port (110) |
| ecc-aws-119-security_group_ingress_is_restricted_traffic_to_postgresql_port_5432 | Security group rule allows internet traffic to PostgreSQL port (5432) |
| ecc-aws-120-security_group_ingress_is_restricted_traffic_to_smtp_port_25 | Security group rule allows internet traffic to SMTP port (25) |
| ecc-aws-121-security_group_ingress_is_restricted_traffic_to_telnet_port_23 | Security group rule allows internet traffic to Telnet port (23) |
| ecc-aws-124-eks_cluster_version_latest | EKS cluster is not using the latest version |
| ecc-aws-140-rds_without_tag_information | RDS Instances without tags |
| ecc-aws-168-iam_password_policy_one_uppercase_letter | Password policy does not require at least one uppercase letter |
| ecc-aws-169-ensure_no_root_account_access_key_exists | Root user account access key exists |
| ecc-aws-170-iam_password_policy_one_lowercase_letter | Password policy does not require at least one lowercase letter |
| ecc-aws-171-iam_password_policy_one_symbol | Password policy does not require at least one symbol |
| ecc-aws-172-iam_password_policy_one_number | Password policy does not require at least one number |
| ecc-aws-173-iam_password_min_length_ge_14 | Password policy does not require minimum length of 14 characters or greater |
| ecc-aws-174-iam_password_policy_passwd_expires_le_90 | IAM password policy is not configured to expire passwords after 90 days or less |
| ecc-aws-176-cloudtrail_log_validation_enabled | CloudTrail log file validation is disabled |
| ecc-aws-179-cloudtrail_integrated_with_cloudwatch | CloudTrail trails are not integrated with CloudWatch Logs |
| ecc-aws-181-ensure_iam_instance_roles_are_used_for_resource_access_from_instance | IAM instance roles are not used for AWS resource access from instances |
| ecc-aws-183-config_enabled_all_regions | AWS Config is not enabled in all regions |
| ecc-aws-184-cloudtrail_logs_encrypted_using_KMS_CMKs | CloudTrail logs are not encrypted at rest using KMS CMK |
| ecc-aws-185-kms_key_rotation_is_enabled | Rotation for symmetric customer-created CMKs is not enabled |
| ecc-aws-186-security_group_ingress_is_restricted_22 | Security groups allow ingress from 0.0.0.0/0 or ::/0 to remote server administration port (22) |
| ecc-aws-187-security_group_ingress_is_restricted_3389 | Security groups allow ingress from 0.0.0.0/0 or ::/0 to remote server administration port (3389) |
| ecc-aws-188-default_security_group_every_vpc_restricts_all_traffic | VPC default security group does not restrict all traffic |
| ecc-aws-190-encrypted_connection_between_cloudfront_origin | Traffic between a CloudFront distribution and the origin is not enforced to allow HTTPS-only |
| ecc-aws-191-eks_cluster_protected_endpoint_access | EKS cluster endpoint does not have protected access |
| ecc-aws-196-unused_ec2_security_groups | Unused security groups exist |
| ecc-aws-197-codebuild_project_source_repo_url_check | CodeBuild GitHub or Bitbucket source repository URLs do not use OAuth |
| ecc-aws-198-autoscaling_group_health_checks | Auto scaling groups associated with a load balancer do not use health checks |
| ecc-aws-199-unused_eip_should_be_removed |  Unused EC2 EIPs exist |
| ecc-aws-200-elasticsearch_service_domains_in_vpc | Elasticsearch Service domains are not in a VPC |
| ecc-aws-201-elasticsearch_service_domains_encryption_at_rest | Elasticsearch Service domains do not have encryption at rest |
| ecc-aws-203-ebs_snapshots_not_publicly_restorable | EBS snapshots are publicly restorable |
| ecc-aws-210-cloud_front_waf_integration | Cloud Front is not integrated with WAF |
| ecc-aws-212-lambda_in_vpc | Lambda functions are not in a VPC |
| ecc-aws-215-redshift_cluster_prohibit_public_access | Redshift clusters do not prohibit public access |
| ecc-aws-218-codebuild_environment_variables_contain_text_credentials | CodeBuild project environment variables contain clear text credentials |
| ecc-aws-219-rds_snapshot_prohibit_public_access | RDS snapshots do not prohibit public access |
| ecc-aws-221-ec2_managed_ssm_patch_compliance | Amazon EC2 instances managed by Systems Manager have a patch compliance status of NON-COMPLIANT after a patch installation |
| ecc-aws-222-ami_public_access | AMIs are exposed to public access |
| ecc-aws-223-ensure_that_sagemaker_in_vpc | SageMaker is not placed in VPC |
| ecc-aws-231-vpc-subnets_automatic_public_ip_assignment | VPC subnets automatic public ip assignment is enabled |
| ecc-aws-232-sagemaker_does_not_have_direct_internet_access | SageMaker Notebook has direct internet access |
| ecc-aws-237-cloudfront_web_distributions_use_custom_ssl_certificates | Cloudfront web distributions do not use custom SSL certificates |
| ecc-aws-238-cloudfront_web_distributions_with_geo_restriction_enabled | Cloudfront web distribution with geo restriction is not enabled |
| ecc-aws-240-acm_has_certificates_single_domain_names | ACM has certificates with wildcard domain names |
| ecc-aws-241-acm_has_no_unused_certificates | AWS Certificate Manager (ACM) has unused certificates |
| ecc-aws-242-cloudfront_distribution_access_logging | AWS CloudFront distribution with access logging is disabled |
| ecc-aws-243-invalid_or_failed_certificates_are_removed_from_acm | Invalid or failed certificates are not removed from ACM |
| ecc-aws-245-alb_is_protected_by_waf_regional | ALB is not protected by WAF regional |
| ecc-aws-247-managed_policies_instead_of_inline_iam_policies | Inline IAM policies are in use |
| ecc-aws-248-k8s_cluster_network_firewall_inbound_rule_permissive_to_all_traffic | Kubernetes Engine Clusters network firewall inbound rule is overly permissive to all traffic |
| ecc-aws-249-expired_certificates_are_removed_from_acm | Expired certificates are not removed from the AWS Certificate Manager (ACM) |
| ecc-aws-250-rest_api_gateway_is_set_to_private | API endpoint type in the API gateway is not private and exposed to the public internet |
| ecc-aws-251-api_key_is_required_on_method_request | API Key is not required on Method Request |
| ecc-aws-253-kinesis_streams_encrypted_kms_customer_master_keys | Kinesis streams are not encrypted with KMS CMK |
| ecc-aws-254-kinesis_server_data_at_rest_has_sse | Kinesis Server data at rest has no server-side encryption |
| ecc-aws-255-restrict_outbound_traffic | Outbound traffic is allowed to all ports |
| ecc-aws-256-dynamodb_is_encrypted_using_managed_cmk | DynamoDB is not encrypted using KMS CMK |
| ecc-aws-257-efs_is_encrypted | Amazon EFS file systems are not encrypted |
| ecc-aws-258-efs_is_encrypted_using_managed_cmk | EFS file systems are not encrypted using KMS CMK |
| ecc-aws-259-elasticache_redis_clusters_encryption_at_rest | ElastiCache Redis cluster at-rest encryption is disabled |
| ecc-aws-260-redshift_instances_are_encrypted | Redshift instances are not encrypted |
| ecc-aws-261-rds_cluster_storage_is_encrypted | Unencrypted RDS cluster storage is in use |
| ecc-aws-262-expired_route53_domain_names | Expired Route53 domain name |
| ecc-aws-263-enable_elb_access_logs | Application or Network Load Balancer access logs is disabled |
| ecc-aws-264-update_security_policy_of_network_load_balancer | Security Policy of the Network Load Balancer is not updated |
| ecc-aws-267-guardduty_service_is_enabled | Amazon GuardDuty service is not enabled |
| ecc-aws-272-eliminate_use_root_user_for_administrative_and_daily_tasks | Root user is used for administrative and daily tasks |
| ecc-aws-276-iam_access_analyzer_is_enabled | IAM Access analyzer is not enabled for all regions |
| ecc-aws-277-only_one_active_access_key_available_for_any_single_iam_user | More than one active access key is available for a single IAM user |
| ecc-aws-279-expired_ssl_tls_certificates_stored_in_aws_iam_are_removed | Expired SSL/TLS certificates stored in IAM are not removed |
| ecc-aws-289-ebs_volume_without_encrypt | EBS volume encryption is disabled |
| ecc-aws-291-rds_public_access_disabled | RDS instance is publicly accessible  |
| ecc-aws-292-api_gateway_rest_api_encryption_at_rest | API Gateway REST API cache data is not encrypted at rest |
| ecc-aws-293-security_group_ingress_is_restricted_traffic_to_port_20 | Security groups allow unrestricted access to FTP port 20  |
| ecc-aws-294-clb_connection_draining_enabled | Classic Load Balancers connection draining is not enabled |
| ecc-aws-295-elasticsearch_domains_audit_logging_enabled | Elasticsearch domains audit logging is not enabled  |
| ecc-aws-297-elasticsearch_domains_configured_with_at_least_three_dedicated_master_nodes | Elasticsearch domains are not configured with at least three dedicated master nodes |
| ecc-aws-298-elasticsearch_domain_connections_encrypted_using_TLS_1_2 | Connections to Elasticsearch domains are not encrypted using TLS 1.2 |
| ecc-aws-299-rds_db_clusters_configured_to_copy_tags_to_snapshots | RDS DB clusters are not configured to copy tags to snapshots |
| ecc-aws-300-rds_db_instances_configured_to_copy_tags_to_snapshots | RDS DB instances are not configured to copy tags to snapshots |
| ecc-aws-306-redshift_clusters_audit_logging_enabled | Redshift clusters audit logging is disabled |
| ecc-aws-308-ecs_services_public_ip_addresses_not_assigned_automatically | Amazon ECS services public IP addresses are assigned to them automatically  |
| ecc-aws-309-security_group_ingress_is_restricted_traffic_to_port_135 | Security groups allow unrestricted access to RPC port 135 |
| ecc-aws-310-security_group_ingress_is_restricted_traffic_to_port_143 | Security groups allow unrestricted access to IMAP port 143 |
| ecc-aws-312-security_group_ingress_is_restricted_traffic_to_mssql_ports | Security groups allow unrestricted access to MSSQL ports 1433, 1434 |
| ecc-aws-313-security_group_ingress_is_restricted_traffic_to_port_4333 | Security groups allow unrestricted access to ahsp port 4333 |
| ecc-aws-314-security_group_ingress_is_restricted_traffic_to_port_5500 | Security groups allow unrestricted access to fcp-addr-srvr1 port 5500 |
| ecc-aws-315-security_group_ingress_is_restricted_traffic_to_port_5601 | Security groups allow unrestricted access to Kibana port 5601 |
| ecc-aws-316-security_group_ingress_is_restricted_traffic_to_port_8080 | Security groups allow unrestricted access to proxy port 8080 |
| ecc-aws-317-security_group_ingress_is_restricted_traffic_to_elasticsearch_service_ports | Security groups allow unrestricted access to Elasticsearch service ports 9200, 9300 |
| ecc-aws-318-rds_database_cluster_engine_no_default_ports | RDS database clusters are using a database engine default ports |
| ecc-aws-319-rds_instances_storage_is_encrypted | RDS instances storage not encrypted |
| ecc-aws-320-rds_snapshots_storage_is_encrypted | RDS snapshot storage not encrypted |
| ecc-aws-322-api_gateway_rest_api_stages_ssl_certificates_configured | API Gateway REST API stages are not configured to use SSL certificates for backend authentication |
| ecc-aws-323-rest_api_aws_x_ray_enabled | API Gateway REST API stages do not have AWS X-Ray tracing enabled |
| ecc-aws-324-cloudfront_default_root_object_configured | CloudFront distributions do not have a default root object configured |
| ecc-aws-326-cloudfront_origin_failover_configured | CloudFront distributions origin failover is not configured |
| ecc-aws-327-dms_replication_not_public | AWS Database Migration Service replication instances are public |
| ecc-aws-329-dynamodb_tables_pitr_enabled | DynamoDB tables do not have point-in-time recovery enabled |
| ecc-aws-330-dynamodb_dax_encryption_enabled | DynamoDB Accelerator clusters are not encrypted at rest |
| ecc-aws-331-ec2_stopped_instance | Stopped EC2 instances are not removed after a specified time period |
| ecc-aws-332-ec2_instance_no_public_ip | EC2 instances have public IP address |
| ecc-aws-333-ec2_service_use_vpc_endpoints | EC2 is not configured to use VPC endpoints that are created for the EC2 service |
| ecc-aws-334-vpc_unused_network_acl | Unused network access control lists are not removed |
| ecc-aws-335-ec2_instance_should_not_use_multiple_eni | EC2 instances are using multiple ENIs |
| ecc-aws-336-ecs_task_definitions_secure_networking_modes_and_user_definitions | Amazon ECS task definitions do not have secure networking modes and user definitions |
| ecc-aws-337-efs_in_backup_plan | Amazon EFS volumes are not in backup plans |
| ecc-aws-338-elastic_beanstalk_enhanced_health_reporting_enabled | Elastic Beanstalk environments do not have enhanced health reporting enabled |
| ecc-aws-339-alb_drop_invalid_http_header | Application load balancers are not configured to drop invalid HTTP headers |
| ecc-aws-341-elb_deletion_protection_enabled | Application, Network or Gateway Load Balancer deletion protection is not enabled |
| ecc-aws-342-alb_http_to_https_redirection_enabled | Application Load Balancer is not configured to redirect all HTTP requests to HTTPS |
| ecc-aws-343-emr_master_nodes_no_public_ip | Amazon EMR cluster master nodes have public IP addresses |
| ecc-aws-344-elasticsearch_node_to_node_encryption_enabled | Elasticsearch domains data sent between nodes is not encrypted |
| ecc-aws-345-elasticsearch_error_logging_to_cloudwatch_enabled | Elasticsearch domain error logging to CloudWatch Logs is not enabled |
| ecc-aws-346-rds_instance_enhanced_monitoring_enabled | Enhanced monitoring is not configured for RDS DB instances |
| ecc-aws-347-rds_cluster_deletion_protection_enabled | RDS clusters deletion protection is not enabled |
| ecc-aws-348-rds_instance_deletion_protection_enabled | RDS DB instances deletion protection is not enabled |
| ecc-aws-349-rds_oracle_logging_enabled | Oracle database logging is disabled |
| ecc-aws-350-rds_postgresql_logging_enabled | PostgreSQL database logging is disabled |
| ecc-aws-351-rds_mysql_logging_enabled | MySQL database logging is disabled |
| ecc-aws-353-rds_sql_server_logging_enabled | SQL Server database logging is disabled |
| ecc-aws-354-rds_aurora_logging_enabled | Aurora database logging is disabled |
| ecc-aws-355-rds_aurora_mysql_logging_enabled | Aurora-MySQL database logging is disabled |
| ecc-aws-356-rds_aurora_postgresql_logging_enabled | Aurora-PostgreSQL database logging is disabled |
| ecc-aws-357-rds_instance_iam_authentication_configured | IAM authentication is not configured for RDS instances |
| ecc-aws-358-rds_cluster_iam_authentication_configured | IAM authentication is not configured for RDS clusters |
| ecc-aws-359-rds_aurora_mysql_backtracking_enabled | Amazon Aurora clusters backtracking is disabled |
| ecc-aws-360-rds_cluster_multi_az_enabled | DS DB clusters are not configured for multiple Availability Zones |
| ecc-aws-361-redshift_cluster_encrypted_in_transit | Connections to Redshift clusters are not encrypted in transit |
| ecc-aws-362-redshift_cluster_automatic_snapshot_enabled | Amazon Redshift clusters automatic snapshots are disabled |
| ecc-aws-363-redshift_cluster_automatic_upgrade_to_major_version_enabled | Amazon Redshift automatic upgrades to major versions are disabled  |
| ecc-aws-364-redshift_cluster_enhanced_vpc_routing_enabled | Amazon Redshift clusters are not using enhanced VPC routing |
| ecc-aws-368-sns_kms_encryption_enabled | SNS topics are not encrypted at rest using AWS KMS |
| ecc-aws-370-ec2_instance_managed_by_systems_manager | EC2 instances are not managed by AWS Systems Manager |
| ecc-aws-371-ec2_managed_instance_association_compliance_status_check | Instances managed by Systems Manager do not have association compliance status of COMPLIANT |
| ecc-aws-372-ec2_instance_imdsv2_enabled | EC2 instances do not use IMDSv2 |
| ecc-aws-373-eks_control_plane_logging_enabled | EKS control plane logging is disabled |
| ecc-aws-374-eks_clusters_security_group_traffic_restricted | Amazon EKS clusters security group traffic is not restricted |
| ecc-aws-375-eks_secrets_encrypted | Kubernetes Secrets are not encrypted using KMS CMK |
| ecc-aws-376-ecr_immutable_image_tags | Amazon ECR is not configured with immutable tags |
| ecc-aws-377-ecr_repository_kms_encryption_enabled | Amazon ECR repository does not have encryption with KMS enabled |
| ecc-aws-378-ecr_image_scanning_on_push_enabled | Amazon ECR image scanning on push is disabled |
| ecc-aws-379-postgresql_log_rotation_age_flag_set_to_60 | Maximum log file lifetime is not set correctly for PostgreSQL |
| ecc-aws-380-postgresql_log_rotation_size_flag_set_correctly | Maximum log file size is not set correctly for PostgreSQL |
| ecc-aws-381-postgresql_debug_print_parse_flag_disabled | The 'debug_print_parse' flag is enabled for PostgreSQL |
| ecc-aws-382-postgresql_debug_print_rewritten_flag_disabled | The 'debug_print_rewritten' flag is enabled for PostgreSQL |
| ecc-aws-383-postgresql_debug_print_plan_flag_disabled | The 'debug_print_plan' flag is enabled for PostgreSQL |
| ecc-aws-384-postgresql_debug_pretty_print_flag_enabled | The 'debug_pretty_print' flag is disabled for PostgreSQL |
| ecc-aws-385-postgresql_log_connections_flag_enabled | The 'log_connections' flag is disabled for PostgreSQL |
| ecc-aws-386-postgresql_log_disconnections_flag_enabled | The 'log_disconnections' flag is disabled for PostgreSQL |
| ecc-aws-387-postgresql_log_error_verbosity_flag_set_correctly | The 'log_error_verbosity' flag is not set correctly for PostgreSQL |
| ecc-aws-388-postgresql_log_hostname_flag_disabled | The 'log_hostname' flag is not disabled for PostgreSQL |
| ecc-aws-389-postgresql_log_statement_flag_set_correctly | The 'log_statement' flag is not set correctly for PostgreSQL |
| ecc-aws-390-postgresql_log_destination_flag_set_to_csvlog | The 'log_destination' flag is not set to csvlog for PostgreSQL |
| ecc-aws-391-postgresql_log_checkpoints_flag_enabled | The 'log_checkpoints' flag is not enabled for PostgreSQL |
| ecc-aws-392-postgresql_log_lock_waits_flag_enabled | The 'log_lock_waits' flag is not enabled for PostgreSQL |
| ecc-aws-393-postgresql_log_duration_flag_enabled | The 'log_duration' flag is not enabled for PostgreSQL |
| ecc-aws-394-transit_gateway_default_route_table_association_disabled | Transit gateway default route table association is enabled |
| ecc-aws-395-transit_gateway_default_route_table_propagation_disabled | Transit gateway default route table propagation is enabled |
| ecc-aws-396-rest_api_gateway_is_protected_by_waf | Api gateway is not protected by WAF |
| ecc-aws-397-rest_api_gateway_contend_encoding_enabled | Content encoding is not enabled for API Gateway |
| ecc-aws-398-rest_api_gateway_cache_enabled | Cache is not enabled for api gateway |
| ecc-aws-400-glue_data_catalog_encrypted_at_rest | Data catalog encryption is not enabled for AWS Glue |
| ecc-aws-401-glue_data_catalog_encrypted_with_kms_customer_master_keys | Data catalog for AWS Glue is not encrypted with KMS CMK |
| ecc-aws-402-glue_job_bookmarks_encrypted | Job bookmarks encryption is not enabled for AWS Glue |
| ecc-aws-403-glue_cloudwatch_logs_encrypted | CloudWatch logs are not encrypted for AWS Glue |
| ecc-aws-404-glue_s3_encryption_enabled | S3 is not encrypted for AWS Glue |
| ecc-aws-405-emr_kerberos_authentication_enabled | Kerberos authentication is not enabled for EMR clusters |
| ecc-aws-407-emr_clusters_in_vpc | EMR clusters are not in VPC |
| ecc-aws-408-emr_logging_to_s3_enabled | Logging is not enabled for EMR clusters |
| ecc-aws-409-vpc_unused_internet_gateway | Unused Internet Gateways are not removed |
| ecc-aws-411-unused_virtual_private_gateways | Unused Virtual Private Gateways is not removed |
| ecc-aws-413-elasticache_previous_generation_instances_not_used | Elasticache is not using last generation nodes |
| ecc-aws-414-elasticache_automatic_backups | ElastiCache Redis cluster automatic backups are not enabled or a retention period is not set to at least 7 days |
| ecc-aws-415-elasticache_encrypted_in_transit | ElastiCache is not encrypted in transit |
| ecc-aws-416-elasticache_encrypted_at_rest_using_cmk | Elasticache Redis replication group is not encrypted at-rest with KMS CMK |
| ecc-aws-418-elasticache_redis_multi_az_enabled | Elasticache Redis Multi-AZ is not enabled |
| ecc-aws-419-elasticache_redis_auth_enabled | Elasticache redis Auth is not enabled |
| ecc-aws-420-elasticache_latest_version | Elasticache is not using the latest version |
| ecc-aws-425-elasticsearch_slow_logs_enabled | Elasticsearch slow logs is disabled |
| ecc-aws-427-elasticache_auth_token_rotated_every_90_days | Elasticache AUTH token is not rotated every 90 days |
| ecc-aws-429-elasticsearch_encrypted_with_kms_cmk | ElasticSearch is not encrypted with KMS CMK |
| ecc-aws-430-autoscaling_group_cooldown_period | Auto Scaling Groups are not utilizing cooldown period |
| ecc-aws-431-elasticsearch_enforces_https | Elasticsearch does not enforce HTTPS |
| ecc-aws-432-elasticsearch_latest_version | ElasticSearch is not using the latest OpenSearch version |
| ecc-aws-433-autoscaling_group_has_associated_elb | Auto Scaling Groups does not have an associated Elastic Load Balancers or Target Groups |
| ecc-aws-434-xray-encrypted_with_kms_cmk | AWS X-Ray is not encrypted using KMS CMK  |
| ecc-aws-435-workspaces_unused_instances | Unused Workspaces instances are not removed |
| ecc-aws-436-autoscaling_group_utilize_multi_az | Auto Scaling Groups do not utilize multiple Availability Zones |
| ecc-aws-437-workspaces_instances_are_healthy | Workspaces instances are unhealthy |
| ecc-aws-438-autoscaling_group_has_valid_configuration | Auto Scaling Group has invalid configuration |
| ecc-aws-439-workspaces_storage_encrypted | Workspaces storage is not encrypted |
| ecc-aws-440-backup_service_compliant_lifecycle_enabled | Amazon Backup plan has a non-compliant lifecycle configuration |
| ecc-aws-442-backups_encrypted_with_kms_customer_master_keys | Backup vaults are not encrypted at rest using KMS CMK |
| ecc-aws-444-use_secure_ssl_protocols_between_cloudfront_origin | Cloudfront origin uses not latest SSL certificate |
| ecc-aws-445-rds_mysql_instances_latest_major_version | RDS MySQL instances are not using latest major version |
| ecc-aws-447-sqs_encrypted_with_kms_cmk | Ensure SQS is not encrypted with KMS CMK |
| ecc-aws-448-cloudfront_distribution_fieldlevel_encryption | CloudFront distributions do not enforce field-level encryption |
| ecc-aws-449-sqs_not_open_to_everyone | SQS queue is open to everyone |
| ecc-aws-451-postgresql_log_parser_stats_flag_is_disabled | The 'log_parser_stats' flag is enabled for PostgreSQL |
| ecc-aws-452-cloudtrail_logs_management_events | Management events are not included into CloudTrail trails configuration |
| ecc-aws-453-event_bus_is_exposed_to_everyone | AWS CloudWatch event bus is exposed to everyone |
| ecc-aws-454-postgresql_log_planner_stats_flag_disabled | The 'log_planner_stats' flag is enabled for PostgreSQL |
| ecc-aws-455-postgresql_log_executor_stats_flag_disabled | The 'log_executor_stats' flag is enabled for PostgreSQL |
| ecc-aws-457-postgresql_log_min_error_statement_flag_set_correctly | The 'log_min_error_statement' flag is not set correctly for PostgreSQL |
| ecc-aws-458-glacier_vault_access_policy_does_not_allow_actions_from_all_principals | Glacier Vault policy allows actions from all principals |
| ecc-aws-459-config_delivery_failed | Amazon Config recorder is failing |
| ecc-aws-461-dms_latest_version | DMS replication instances are not using latest version |
| ecc-aws-464-sagemaker_instances_encrypted_with_kms_cmk | Ensure Sagemaker instances are not encrypted with KMS CMK |
| ecc-aws-469-dms_auto_minor_version_upgrade | Amazon DMS replication instances Auto Minor Version Upgrade feature disabled |
| ecc-aws-470-dms_replication_instances_encrypted_with_kms_cmk | Amazon DMS replication instances not encrypted with KMS CMK |
| ecc-aws-471-oracle_audit_sys_operations_flag_enabled | The 'audit_sys_operations' flag for Oracle is disabled |
| ecc-aws-472-oracle_audit_trail_flag_set_correctly | The 'audit_trail' flag is not set correctly for Oracle |
| ecc-aws-473-oracle_global_names_flag_enabled | The 'global_names' flag for Oracle is disabled |
| ecc-aws-474-oracle_remote_listener_flag_empty | The 'remote_listener' flag for Oracle is not empty |
| ecc-aws-475-oracle_sec_max_failed_login_attempts_flag_is_3_or_less | The 'sec_max_failed_login_attempts' flag for Oracle is not set to 3 or less |
| ecc-aws-476-oracle_sec_protocol_error_further_action_flag_set_to_drop_3 | The 'sec_protocol_error_further_action' flag for Oracle is not set to '(DROP,3)' |
| ecc-aws-477-oracle_sec_protocol_error_trace_action_flag_set_to_log | The 'sec_protocol_error_trace_action' flag for Oracle is not set to 'LOG' |
| ecc-aws-478-oracle_sec_return_server_release_banner_flag_disabled | The 'sec_return_server_release_banner' flag for Oracle is enabled |
| ecc-aws-479-oracle_sql92_security_flag_enabled | The 'sql92_security' flag for Oracle is disabled |
| ecc-aws-480-oracle_trace_files_public | The '_trace_files_public' flag for Oracle is enabled |
| ecc-aws-481-oracle_resource_limit_flag_enabled | The 'resource_limit' flag for Oracle is disabled |
| ecc-aws-482-dms_multi_az_enabled | Amazon DMS replication instances do not have the Multi-AZ feature enabled |
| ecc-aws-487-ebs_volume_encrypted_with_kms_cmk | EBS volume not encrypted with KMS CMK |
| ecc-aws-488-ebs_snapshot_encrypted | EBS snapshot encryption is disabled |
| ecc-aws-489-unused_ebs_volumes | Unused EBS volumes exist |
| ecc-aws-490-unused_ec2_access_keys | Unused key pairs exist |
| ecc-aws-492-mysql_sql_mode_flag_contains_strict_all_tables | The 'sql_mode' flag for MySQL not contains 'strict_all_tables' |
| ecc-aws-493-workspaces_images_not_older_than_90_days | Workspaces images are older than 90 days  |
| ecc-aws-494-workspaces_web_access_disabled | Workspaces web access is enabled  |
| ecc-aws-495-fsx_all_types_of_file_systems_encrypted_with_kms_cmk | AWS FSx file system is not encrypted with KMS CMK |
| ecc-aws-496-kinesis_firehose_delivery_streams_encrypted_using_SSE | Kinesis Data Firehose delivery streams are not encrypted using Server-side encryption |
| ecc-aws-497-lambda_active_tracing_enabled | Lambda has active tracing disabled |
| ecc-aws-499-sagemaker_endpoint_configuration_encrypted | Sagemaker endpoint configurations are not encrypted with KMS CMK |
| ecc-aws-500-lambda_variables_encrypted_with_kms_cmk | Lambda environment variables not encrypted with KMS CMK |
| ecc-aws-501-sagemaker_instance_root_disabled | Sagemaker instances root access enabled |
| ecc-aws-502-mq_broker_auto_minor_version_upgrade_enabled | MQ auto minor version upgrade not enabled |
| ecc-aws-503-mq_broker_logging_enabled | MQ broker logging not enabled |
| ecc-aws-504-sagemaker_network_isolation_enabled | Sagemaker model network isolation disabled  |
| ecc-aws-505-route53_domain_automatic_renewal_enabled | Route53 has automatic domain renewal disabled |
| ecc-aws-506-mq_broker_not_publicly_accessible | MQ is publicly accessible |
| ecc-aws-507-route53_domain_expires_in_30_days | Route53 domain name expire in less 30 days |
| ecc-aws-508-mq_broker_open_to_all_ports_protocols | Mq broker not restricted only to default ports |
| ecc-aws-510-route53_hosted_zone_records_health_check_configured | Route53 hosted zone records is not configured with health check |
| ecc-aws-511-msk_data_encrypted_with_kms_cmk | MSK not encrypted with KMS CMK |
| ecc-aws-512-msk_encryption_in_transit_enabled | MSK encryption in transit not set only to 'TLS'. |
| ecc-aws-513-route53_query_logging_enabled | Route53 query logging not enabled |
| ecc-aws-514-msk_logging_enabled | MSK Logging not enabled |
| ecc-aws-515-rds_encrypted_with_kms_cmk | RDS instances are not encrypted with KMS CMK |
| ecc-aws-516-sns_encrypted_with_kms_cmk | SNS topics are not encrypted at rest using KMS CMK |
| ecc-aws-517-redshift_user_activity_logging_enabled | AWS Redshift user activity logging is disabled |
| ecc-aws-519-redshift_not_using_default_port | Amazon Redshift uses default port 5439 |
| ecc-aws-520-redshift_encrypted_with_kms_cmk | AWS Redshift instances are not encrypted with KMS CMK |
| ecc-aws-521-redshift_parameter_group_require_ssl | AWS Redshift parameter group not require SSL |
| ecc-aws-522-route53_transfer_lock_enabled | Route 53 domain Transfer Lock is disabled |
| ecc-aws-524-rest_api_gateway_access_logging_enabled | API Gateway REST API have access logging disabled |
| ecc-aws-525-ecs_exec_logging_encryption_enabled | ECS Cluster execute command logging encryption is disabled |
| ecc-aws-526-rest_api_gateway_logs_set_correctly | API Gateway REST API does not have logging correctly configured |
| ecc-aws-527-mwaa_encrypted_with_kms_cmk | Managed Workflows for Apache Airflow data is not encrypted with KMS CMK |
| ecc-aws-528-kinesis_video_stream_encrypted_with_kms_cmk | AWS Kinesis Video Streams are not encrypted with KMS customer master keys |
| ecc-aws-531-autoscaling_launch_config_public_ip_disabled | Auto Scaling launch configuration public ip association is enabled |
| ecc-aws-532-glue_connection_passwords_encrypted | Glue connection password is not encrypted |
| ecc-aws-537-fsx_lustre_logging_enabled | FSx Lustre file logging is disabled |
| ecc-aws-538-ds_directory_not_open_to_large_scope | DS directory is open to a large scope |
| ecc-aws-539-fsx_lustre_retention_period_set_at_least_to_7_days | FSx Lustre file system does not have retention period set at least to 7 days |
| ecc-aws-542-workspaces_maintenance_mode_enabled | Workspaces maintenance mode disabled |
| ecc-aws-547-cloudtrail_logs_data_events | Data events are not included into Amazon CloudTrail trails configuration |
| ecc-aws-548-workspaces_storage_encrypted_with_cmk | Workspaces storage is not encrypted with KMS CMK |
| ecc-aws-550-ami_without_tag_information | AMI without tag information |
| ecc-aws-551-ebs_without_tag_information | EBS volumes without tag information |
| ecc-aws-552-ebs_snapshot_without_tag_information | EBS snapshot without tag information |
| ecc-aws-553-eip_without_tag_information | EIP without tag information |
| ecc-aws-555-eni_without_tag_information | ENI without tag information |
| ecc-aws-556-internet_gateway_without_tag_information | Amazon Internet Gateway without tag information |
| ecc-aws-557-nat_gateway_without_tag_information | Amazon Nat Gateway without tag information |
| ecc-aws-558-network_acl_without_tag_information | Amazon Network ACLs without tag information |
| ecc-aws-559-route_table_without_tag_information | Amazon Route table without tag information |
| ecc-aws-560-security_group_without_tag_information | Security group without tag information |
| ecc-aws-561-subnet_without_tag_information | Amazon Subnet without tag information |
| ecc-aws-562-transit_gateway_without_tag_information | Amazon Transit gateway without tag information |
| ecc-aws-563-transit_gateway_attachment_without_tag_information | Amazon Transit gateway attachment without tag information |
| ecc-aws-564-peering_connection_without_tag_information | Amazon peering connection without tag information |
| ecc-aws-565-vpc_without_tag_information | VPC without tag information |
| ecc-aws-566-vpc_endpoint_without_tag_information | VPC endpoint without tag information |
| ecc-aws-567-acm_without_tag_information | Amazon ACM without tag information |
| ecc-aws-568-app_flow_without_tag_information | Amazon AppFlow without tag information |
| ecc-aws-569-auto_scaling_group_without_tag_information | Auto Scaling Group without tag information |
| ecc-aws-574-cloudformation_stacks_without_tag_information | Amazon cloudformation stacks without tag information |
| ecc-aws-575-cloudfront_distributions_without_tag_information | Cloudfront distributions without tag information |
| ecc-aws-578-cloudtrail_without_tag_information | Cloudtrail without tag information |
| ecc-aws-580-codebuild_without_tag_information | Amazon Codebuikd without tag information |
| ecc-aws-582-dax_clusters_without_tag_information | DynamoDB Accelerator clusters without tag information |
| ecc-aws-583-dlm_without_tag_information | AWS DLM lifecycle policy without tag information |
| ecc-aws-584-dms_without_tag_information | Amazon DMS instance without tag information |
| ecc-aws-585-ecs_without_tag_information | Amazon ECS cluster without tag information |
| ecc-aws-586-eks_without_tag_information | Amazon EKS without tag information |
| ecc-aws-587-efs_without_tag_information | Amazon EFS without tag information |
| ecc-aws-588-elasticache_clusters_without_tag_information | Elasticache without tag information |
| ecc-aws-590-beanstalk_without_tag_information | Amazon Beanstalk topic without tag information |
| ecc-aws-591-elb_without_tag_information | Amazon ELB without tag information |
| ecc-aws-592-emr_without_tag_information | Amazon EMR clusters without tag information |
| ecc-aws-593-elasticsearch_without_tag_information | Amazon ElasticSearch clusters without tag information |
| ecc-aws-596-fsx_without_tag_information | Amazon FSX without tag information |
| ecc-aws-597-fsx_backup_without_tag_information | Amazon FSX Lustre backup without tag information |
| ecc-aws-599-glacier_without_tag_information | Amazon Glacier without tag information |
| ecc-aws-600-glue_job_without_tag_information | Amazon Glue Job without tag information |
| ecc-aws-608-iam_user_without_tag_information | IAM User without tag information |
| ecc-aws-609-iam_role_without_tag_information | IAM Role without tag information |
| ecc-aws-611-msk_clusters_without_tag_information | Amazon MSK clusters without tag information |
| ecc-aws-613-kinesis_data_stream_without_tag_information | Amazon Kinesis data stream without tag information |
| ecc-aws-615-kms_key_without_tag_information | Customer manages key without tag information |
| ecc-aws-616-lambda_functions_without_tag_information | Lambda functions without tag information |
| ecc-aws-617-lightsail_instance_without_tag_information | Amazon Lightsail instance without tag information |
| ecc-aws-618-cloudwatch_log_groups_without_tag_information | Amazon Log group without tag information |
| ecc-aws-619-mq_brokers_without_tag_information | MQ broker without tag information |
| ecc-aws-620-mwaa_without_tag_information | Amazon MWAA without tag information |
| ecc-aws-624-qldb_ledgers_without_tag_information | Amazon QLDB ledger without tag information |
| ecc-aws-625-rds_cluster_without_tag_information | RDS cluster without tag information |
| ecc-aws-626-rds_snapshot_without_tag_information | Amazon RDS snapshot without tag information |
| ecc-aws-627-redshift_clusters_without_tag_information | Amazon Redshift clusters without tag information |
| ecc-aws-630-sagemaker_instances_without_tag_information | Amazon Sagemaker instances without tag information |
| ecc-aws-632-sns_without_tag_information | Amazon SNS topic without tag information |
| ecc-aws-633-sqs_without_tag_information | Amazon SQS without tag information |
| ecc-aws-638-mq_broker_active_deployment_mode | MQ broker active deployment not enabled |
| ecc-aws-639-mq_broker_latest_version | MQ broker not using latest major version |
| ecc-aws-640-mq_broker_encrypted_with_kms_cmk | MQ broker not encrypted with KMS CMK |
| ecc-aws-641_kinesis_streams_shard_level_monitoring_enabled | Kinesis streams shard level monitoring disabled |
| ecc-aws-643-qldb_permission_mode_is_standard | QLDB permission mode is set to 'ALLOW_ALL' |
| ecc-aws-644-qldb_deletion_protection_enabled | QLDB termination protection not enabled |
| ecc-aws-652-mwaa_dag_processing_logs_set_correctly | Managed Workflows for Apache Airflow dag logs not enabled or set correctly |
| ecc-aws-653-mwaa_scheduler_logs_set_correctly | Managed Workflows for Apache Airflow scheduler logs not enabled or set correctly |
| ecc-aws-654-mwaa_task_logs_set_correctly | Managed Workflows for Apache Airflow Task logs not enabled or set correctly |
| ecc-aws-655-mwaa_webserver_logs_set_correctly | Managed Workflows for Apache Airflow Webserver logs not enabled or set correctly |
| ecc-aws-656-mwaa_worker_logs_set_correctly | Managed Workflows for Apache Airflow Worker logs not enabled or set correctly |
| ecc-aws-657-redshift_availability_zone_relocation_enabled | Amazon Redshift clusters availability zone relocation not enabled |
| ecc-aws-664-elasticache_redis_logs_enabled | Elasticache Redis logs disabled |
| ecc-aws-665-elasticache_notifications_enabled | Elasticache notification disabled |
| ecc-aws-669-emr_termination_protection_enabled | EMR termination protection not enabled |
| ecc-aws-672-glue_spark_ui_monitoring_enabled | Glue job spark ui disabled |
| ecc-aws-677-lambda_functions_enhanced_monitoring_enabled | Enhanced Monitoring for Lambda Functions disabled |
| ecc-aws-679-lambda_environment_variables_encrypted_in_transit | Lambda environment variables are not encrypted in transit |
| ecc-aws-680-lambda_latest_runtime_environment_version | Lambda functions not are not using latest runtime environment versions |
| ecc-aws-681-lambda_concurrency_enabled | Lambda reserved concurrency disabled |
| ecc-aws-690-ecs_exec_logging_enabled | ECS Cluster execute command logging is disabled |
| ecc-aws-691-fsx_daily_automatic_backup_enabled | FSx file systems do not have retention period set |
| ecc-aws-692-fsx_netapp_ontap_multi_az_enabled | FSx for NetApp ONTAP file systems do not have Multi-AZ enabled |
| ecc-aws-693-fsx_windows_file_server_multi_az_enabled | FSx for for Windows File Server file systems do not have Multi-AZ enabled |
| ecc-aws-696-alb_desync_mode_check | Application Load Balancers are not configured with defensive or strictest desync mitigation mode |
| ecc-aws-697-api_gw_endpoint_type_check | API Gateway endpoint type not set correctly |
| ecc-aws-702-autoscaling_groups_capacity_rebalancing_enabled | Auto Scaling Groups do not use rebalacing capacity |
| ecc-aws-703-autoscaling_launchconfig_requires_imdsv2 | Auto Scaling launch configuration IMDSv1 enabled |
| ecc-aws-707-clb_desync_mode_check | Classic Load Balancers are not configured with defensive or strictest desync mitigation mode |
| ecc-aws-708-clb-multiple_az | Classic Load Balancers are not configured with multiple Availability Zones |
| ecc-aws-709-clb_cross_zone_load_balancing_enabled | Classic Load Balancers are not configured with cross-zone load balancing. |
| ecc-aws-710-cloudformation_stack_drift_detection_check | CloudFormation Stack has been drifted |
| ecc-aws-712-cloudfront_sni_enabled | Cloudfront Distribution not uses SNI |
| ecc-aws-715-cloudwatch_log_group_encrypted_with_kms_cmk | AWS CloudWatch log groups are not encrypted with KMS CMK |
| ecc-aws-717-codebuild_project_artifact_encryption | CodeBuild project artifact encryption disabled |
| ecc-aws-718-codebuild_project_environment_privileged_check | CodeBuild project environment privileged mode is set to true |
| ecc-aws-719-codebuild_project_logging_enabled | CodeBuild project logging in disabled |
| ecc-aws-720-codebuild_project_s3_logs_encrypted | CodeBuild S3 logs are not encrypted  |
| ecc-aws-721-codedeploy_auto_rollback_monitor_enabled | CodeDeploy AutoRollbackConfiguration or AlarmConfiguration has not been configured or is not enabled.  |
| ecc-aws-723-codedeploy_lambda_allatonce_traffic_shift_disabled | CodeDeploy Lambda AllAtOnce traffic shift disabled |
| ecc-aws-724-codepipeline_s3_artifact_bucket_encrypted_with_kms_cmk | CodePipeline s3 artifact bucket is not encrypted with KMS CMK |
| ecc-aws-725-cloudwatch_log_group_retention_period_check | CloudWatch Log Group does not have retention period set correctly |
| ecc-aws-734-ec2_instance_detailed_monitoring_enabled | EC2 instances detailed monitoring disabled |
| ecc-aws-739-ec2_token_hop_limit_check | EC2 instances token hop limit set correctly |
| ecc-aws-740-ec2_transit_gateway_auto_vpc_attach_disabled | Transit gateway automatically accept VPC attachment requests |
| ecc-aws-741-ecr_private_lifecycle_policy_configured | ECR repository does not have any lifecycle policies configured |
| ecc-aws-744-ecs_fargate_latest_platform_version | ECS Fargate not latest platform version |
| ecc-aws-745-ecs_task_definition_memory_hard_limit | Amazon ECS task definitions memory hard limit is not set |
| ecc-aws-746-ecs_task_definition_pid_mode_check | Amazon ECS task definitions pid mode set to 'host' |
| ecc-aws-751-eks_cluster_oldest_supported_version | EKS cluster is using unsupported version |
| ecc-aws-755-elbv2_multiple_az | Application, Gateway and Network Load Balancers are not configured with multiple Availability Zones |
| ecc-aws-760-iam_group_has_users_check | IAM group doesn't have users |
| ecc-aws-762-lambda_vpc_multi_az_check | Lambda functions are not operate in more than one Availability Zone |
| ecc-aws-769-opensearch_access_control_enabled | Opensearch fine grained access control disabled |
| ecc-aws-770-rds_automatic_minor_version_upgrade_enabled | AUtomatic minor version upgrade is not configured for RDS DB instances |
| ecc-aws-771-rds_cluster_default_admin_check | Amazon RDS cluster uses default Admin username |
| ecc-aws-773-rds_instance_default_admin_check | Amazon RDS instance uses default Admin username |
| ecc-aws-776-redshift_default_admin_check | Amazon Redshift uses default Admin username |
| ecc-aws-777-redshift_default_db_name_check | Redshift clusters uses the default database name |
| ecc-aws-780-sns_topic_message_delivery_notification_enabled | Amazon SNS topic message delivery notification is disabled |
| ecc-aws-787-mwaa_latest_version | Managed Workflows for Apache Airflow not using latest version |
| ecc-aws-800-dax_ecnrypted_in_transit | DynamoDB Accelerator clusters encryption in transit of data is disabled |
| ecc-aws-808-clb_internet_facing | Amazon CLB is internet facing |
| ecc-aws-809-elb_internet_facing | Amazon ELB is internet facing |
| ecc-aws-821-acm_certificate_not_using_a_minimum_of_2048-bit_key_for_rsa_certificate | ACM has certificates minimum rsa key is not 2048 bit |
| ecc-aws-835-inactive_iam_access_keys_are_not_deleted | Inactive access keys are not deleted |
| ecc-aws-897-security_hub_enabled | Security Hub is not enabled |
| ecc-aws-899-s3_event_notifications_enabled | S3 buckets should have event notifications enabled |
| ecc-aws-902-vpc_vpn_2_tunnels_up | One or both VPN tunnels for an AWS Site-to-Site VPN connection are in DOWN status |
| ecc-aws-904-autoscaling_launch_config_hop_limit | Auto Scaling launch configuration hop limit is greater than 1 |
| ecc-aws-906-ecs_containers_readonly_access | ECS container is not limited to read-only access to root file systems |
| ecc-aws-907-ecs_no_environment_secrets | Amazon ECS secrets passed as container environment variables |
| ecc-aws-911-kms_cmk_not_scheduled_for_deletion | KMS keys should not be unintentionally deleted |
| ecc-aws-917-waf_global_webacl_not_empty | A WAF global web ACL does not have at least one rule or rule group |
| ecc-aws-922-acm_certificate_transparency_logging_enabled | ACM transparency logging disabled |
| ecc-aws-938-cloudfront_encryption_in_transit | CloudFront distribution not encrypted in transit |
| ecc-aws-939-ebs_default_encryption_enabled | EBS volume default encryption disabled |
| ecc-aws-948-imported_and_acm_certificates_expire_in_one_month | Imported and ACM-issued certificates expire in less than a month |
| ecc-aws-949-key_pair_without_tag_information | Amazon Key pair without tag information |
| ecc-aws-950-autoscaling_launch_template | EC2 Auto Scaling groups is not using EC2 launch templates |
| ecc-aws-951-clb_acm_certificate_required | Classic Load Balancers with HTTPS/SSL listeners do not use certificate provided by AWS Certificate Manager |
| ecc-aws-953-lambda_function_settings_check | Lambda functions should not use no longer supported runtimes |
| ecc-aws-955-ecs_containers_nonprivileged | ECS containers should not run in privileged parameter |
| ecc-aws-958-cloudfront_s3_origin_non_existent_bucket | CloudFront distributions are pointing to non-existent S3 origins |
| ecc-aws-961-cloudfront_origin_access_control_enabled | CloudFront distributions do not have origin access control enabled |
| ecc-aws-962-glue_job_latest_version | Amazon Glue Job not latest version |
| ecc-aws-963-glue_job_logging_enabled | Glue job logging disabled | 