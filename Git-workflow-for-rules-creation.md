
---

## Table of Contents
1. [Git branching strategy](#Git-branching-strategy)  
2. [Git workflow for rules creation](#Git-workflow-for-rules-creation) 
3. [Repository layout for static rules](#Repository-layout-for-static-rules)  

---

## Git branching strategy

![image](images/git-strategy.png)

1.  The main development is done in the **feature branches**.
    1.  One feature branch should contain one new rule.
    2.  Or you can use one feature branch, if you update a bunch of files at once, based on the same common characteristic
2.  **Features** are **merged into the main** branch (after all tests in Github CI/CD pipeline have successfully passed).

## Git workflow for rules creation

When you have a (Issue) ticket assigned for you to create a new rule, you should follow the next steps:

1.  **Fork and clone the repository** of the cloud stream and navigate to its folder.

    ```bash
    git clone https://github.com/epam/ecc-aws-rulepack.git
    cd ecc-aws-rulepack
    ```
      
    
2.  **Checkout to a main** branch, and from this branch **create a new** one for a new rule.  
    The new branch should have the following name format: **feature/<rule_name>.**  
    For instance, a new branch should be created like this:
    ```bash
    git switch main
    git switch -c "feature/ecc-aws-010-policy_name"
    ```
      
    
3.  Now you can start working on a rule.  
    a.  Create a file **<policy_name>.yml** for future rule in **policies/** folder. How to name a file you can find here - [Rule file name convention](https://github.com/epam/ecc-aws-rulepack/wiki/Rules-name-convention-aws)  
    b.  Create in **terraform/<policy_name>/**  **green**, **red**, and **iam** folders.  
    c.  Create **placebo-green** and **placebo-red** folders in **tests/<policy_name>/**.  
    d.  Create _**<policy_number>**_**-policy.json** file in **terraform/<policy_name>/iam/** with minimum required permissions for a user to run Custodian policy.  
    e.  Create **red_policy_test.py** in **tests/<policy_name>/**.  
    f.  (Optional) Create **green_policy_test.py** in **tests/<policy_name>/** in case rule requires it.

    ```bash
    policy_name=<policy_name>
    policy_number=<policy_index_number>
    
    touch policies/$policy_name.yml
    mkdir -p terraform/$policy_name/{green,red,iam}
    mkdir -p tests/$policy_name/{placebo-green,placebo-red}
    touch terraform/$policy_name/iam/$policy_number-policy.json
    touch tests/$policy_name/red_policy_test.py
    ```

    <details>
    <summary>Click here to expand for example...</summary>
    <br/>

    ```bash
    touch policies/ecc-aws-383-route-has-network-tag.yml
    mkdir -p terraform/ecc-aws-383-route-has-network-tag/{green,red,iam}
    mkdir -p tests/ecc-aws-383-route-has-network-tag/{placebo-green,lacebo-red}
    touch terraform/ecc-aws-383-route-has-network-tag/iam/383-policy.json
    touch tests/ecc-aws-383-route-has-network-tag/red_policy_test.py
    ```
    </details>
          
4.  When you've finished with a rule, execute `git status` to check that all necessary files are ready, and you accidentally didn't edit unnecessary files.
5.  Now, you can **stage, commit and push** your changes.  

    Commit message structure is  **type: message**
    
    For example, new: added policy ecc-aws-010-policy_name
    ```bash
    git add .
    git commit -m "new: added policy ecc-aws-010-policy_name"
    git push -u origin feature/ecc-aws-010-policy_name
    ```
    
    Standard types:
    
    | Type | Group name | Comment example | Description |
    | --- | --- | --- | --- |
    | new | New Policies | added policy ecc-aws-010-policy_name | for new policies with terraform files and tests |
    |upd |Updates|updated policies 017, 124 <br> updated a number of policies (see the list in the commit message) | upd due to new policy vision (for example, expanding rule filter conditions) |
    | p-fix | Policy Fixes | fixed policies 043, 342 <br>fixed a number of policies (see the list in the commit message) |fix of the incorrect implementation|
    |tf-fix|Terraform Fixes|fixed terraform for policies 043, 342 <br> fixed a number of terraform files for policies (see the list in the commit message)||
    |t-fix|Test Fixes|fixed tests for policies 043, 342 <br>fixed a number of tests for policies (see the list in the commit message)||
    |del|Deletions|deleted policies 012, 129 <br>deleted terraform for policy 235 <br>deleted tests for policy 012||
    |doc|Documentation Changes|added "How to use" info updated "Smth" info||
    
    *commit with type [new] must include only one policy
    
    *if it's more than 20 updates/fixes in one commit, use the commit message with '(see the list in the commit message)' and then write policy numbers after the blank row:
    
    > upd: updated a number of policies (see the list in the commit message)  
    > 012, 623, 124, 227...
    
    
    Commits with messages, that have no type, will be added to the group Other Changes.
    To exclude a commit from the changelog file use type [skip].
    
    
    > :information_source: **Note**: 
    > To avoid merge conflicts, it's highly recommended before **pushing changes to a remote>branch**, switch to a develop branch, pull changes, switch back to your working branch and>merge develop into your branch.
    > ```bash
    > git switch main
    > git pull
    > git switch feature/<rule_name>
    > git merge main
    > ```

    
      
    
6.  Open Git repository in a Web-browser and **create a pull request into main** branch.
    *   For title enter your branch name: **feature/<rule_name>**.
    *   Select an **Assignee**. It must be someone from your cloud stream or if it isn't possible, assign a pull request (PR) to someone with a sufficient level of competence in your cloud.
    *   In **"Pull options",** check both box "Delete source branch when the pull request is accepted." and "Squash commits when the pull request is accepted.".
    *   Navigate to the **"Changes"** tab, to check your changes again that everything is correct.
    *   Click "Create pull request".


> :information_source: **Note**: 
> If you pushed a branch to a remote repository, but after sometime you do not need it anymore, delete it from there. Do not keep unnecessary branches in a remote repository, keep it only if you need it in the future.

> :warning: **warning**: 
> Under no circumstances should you commit and push secret keys, credentials, or any kind of secret information to a remote repository.

## Repository layout for static rules

The layout represents a base folder and file structure for repositories with static rules. This structure may vary slightly from cloud to cloud, but in most cases, you need to adhere to it.

*   **_iam_** - contains a JSON file with minimal permissions to create a custom role in AWS account that is able to run all Cloud Custodian rules in the repository. For more information: https://aws.amazon.com/iam/features/manage-permissions/
*   **_policies_** - contains rules in _.yml_ format. Check our naming convention - [Rules name convention](https://github.com/epam/ecc-aws-rulepack/wiki/Rules-name-convention-aws).
*   **_terraform_** - contains terraform scripts for each rule in the repository. Check how to write terraform scripts - [Terraform - Guide](https://github.com/epam/ecc-aws-rulepack/wiki/Terraform-Guide-AWS).
*   **_terraform/\<rulename\>/iam_** - contains JSON file with permissions for creating a custom role with minimal permissions that is able to run a specific Cloud Custodian rule in the repository.
*   **_tests_** - contains the python test file _red_policy_test.py_ and folders with records of green and red infrastructure in json files. In some rare cases, it may contain the _green_policy_test.py_ test file.
*   **_CHANGELOG.md_** and **_version_** - contains information about recent updates in the repository. It is updated once a week at the end of the sprint.

![image](images/repository_structure.png)