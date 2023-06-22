
---

## Table of Contents
1. [Rule file name](#Rule-file-name)  
2. [Custodian policy name](#Custodian-policy-name)  
3. [Folders names](#Folders-names)

---

## Rule file name

**File name** with a rule should have the following format: **ecc-[cloud]-[id]-[policy_name].yml**

Where: 

*   **cloud –** the name of the cloud (aws, gcp, azure)
*   **id –** is a policy ID from Ruleset
*   **policy_name –** summary of the contents of the rule

**policy_name** must comply with the following rules:

*   the name has only lower letters
*   underline is used to separate words
*   not too long

|Examples|
| :--- |
| _ecc-aws-240-acm_has_certificates_single_domain_names.yml_  |
| _ecc-gcp-001-corporate_login_credentials.yml_  |
| _ecc-azure-071-cis_app_last_php.yml_ |

## Custodian policy name

The **name of the custodian policy** should match the file name, e.g. file name with a rule is _**ecc-aws-279-expired_ssl_tls_certificates_stored_in_aws_iam_are_removed.yml**_ then custodian policy should have the same name:

![image](images/rule_names_aws.png)

## Folders names

**The folders** with **terraform** scripts and **test** folder should also have the same name as a rule.