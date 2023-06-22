
\* DoD (Definition of Done)

---
## Table of Contents
1. [Create Terraform script](#Create-Terraform-script)  
2. [Create static rule](#Create-static-rule)  
  2.1. [Reverse rules](#Reverse-rules)  
3. [Write Python test](#Write-Python-test)  
4. [Create a file with minimal permissions](#Create-a-file-with-minimal-permissions)  
---


## Create Terraform script

In order to test the rules, we create two infrastructures using Terraform – **<span style="color: red;">red</span>** and **<span style="color: green;">green</span>**.
The **<span style="color: green;">green</span>** one is used to check that rule returns **0 resources**, when there are no resources that violate the rule. There can be **several green infrastructures** to check each case that can happen when we use our rules to scan customers' cloud infrastructure.  
The **<span style="color: red;">red</span>** one is used to check that rule returns **1 resource**, when there is a resource that violates the rule. There can be **several red infrastructures** to check each case that can happen when we use our rules to scan customers' cloud infrastructure.  

These terraform scripts must be written in accordance with this guide – [Terraform - Guide](https://github.com/epam/ecc-aws-rulepack/wiki/Terraform-Guide-AWS).
You should add comments to scripts if some steps must be done manually, or if you think these comments can help others to run terraform infrastructure successfully as it was designed. 

> :warning: **Warning**:
    Before applying terraform, you must **check the** **cost** of resources that you are creating.  
    Use the **cheapest configuration** for resources that you create and do not forget to **shut them down** when you no longer need them.  
    Sometimes they can be expensive and you should work quickly to avoid spending a lot of money. In this case, it's better to prepare a rule and test file in advance.

## Create static rule

Rules name convention - see [here](https://github.com/epam/ecc-aws-rulepack/wiki/Rules-name-convention-aws)

A policy should have the following format:

```yaml
policies:
  - name: ecc-[cloud]-[id]-[rule_name]
    resource: [cloud].[resource_name]
    description: |
      [Policy description in case a resource(-s) found] 
    filters:
      ...
```
<details>
<summary>Click here to expand an example...</summary>
<br/>

```yaml  
policies:
  - name: ecc-aws-080-bucket_policy_allows_https_requests
    resource: aws.s3-light
    description: |
      S3 Bucket Policy allows HTTP requests
    filters:
      ...
```
</details>
<br/>

**Check that rule works.** Deploy <span style="color: green;">green</span> and <span style="color: red;">red</span> terraform infrastructure and run a rule.

### Reverse rules

From time to time, we come across rules that do not require to return all resources that violate a rule, but return an AWS account that does not have **at least ONE resource** that satisfies all conditions in a rule.  
These rules have _**resource**_ set to _**aws.account**_ and return 0 accounts for green infrastructure and a maximum of 1 for the red one. We use custom filters for this purpose.

An example of such rule is:

In this example, rule checks that at least ONE RDS Event subscription matches all checks, otherwise it returns 1 resource - an ID of an AWS account that doesn't have RDS event notifications subscription configured for database parameter group events.
```bash
policies:
  - name: ecc-aws-303-rds_database_parameter_group_events_notification_exists
    resource: aws.account
    description: |
      RDS event notifications subscription is not configured for database parameter group events
    filters:
      - type: rds-sns-subscription-filter
        check_in: rds
        key: SourceType=='db-parameter-group' && SourceIdsList==null && ( EventCategoriesList==null || EventCategoriesList.contains(@, 'configuration change')==\`true\`) && Enabled==\`true\`
        value: true
        op: eq
```
  
## Write Python test

For AWS and GCP follow this guide - [Python unit tests](https://github.com/epam/ecc-aws-rulepack/wiki/Python-unit-tests)

## Create a file with minimal permissions 

Create a file with minimal permissions for running the rule.

Update [iam/All-permissions.json](https://github.com/epam/ecc-aws-rulepack/iam/All-permissions.json) file, make sure there are no duplicates