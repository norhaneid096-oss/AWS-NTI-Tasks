## Step 1: Enable IAM Access to Billing
1. Log in to the AWS Console using the Root Account.
2. Navigate to Account settings -> IAM User and Role Access to Billing Information.
3. Click Edit, check "Activate IAM Access", and click Update.## Step 1: Enable IAM Access to Billing
![IAM user and role access to Billing information ](IAM%20user%20and%20role%20access%20to%20Billing%20information.png)


#### Step 2: Create IAM Admin User
1. Search for **IAM** in the AWS console search bar and go to the IAM Dashboard.
2. Click on **Users** from the left menu, then click **Create user**.
3. Set the User name to `NTI-Admin`.
4. Enable **AWS Management Console access** and select **I want to create an IAM user**.
5. Set a **Custom password** and uncheck "Users must create a new password at next sign-in".

![Configuring IAM User Details](Creat-User.png)

#### Step 3: Assign Permissions (AdministratorAccess)
1. In the **Permissions options**, select **Attach policies directly**.
2. In the search box, type **`AdministratorAccess`** and check the box next to it.
3. This policy grants full access to AWS services and resources.
4. Click **Next** to proceed to the review page.

![Assigning AdministratorAccess Policy](User-Premissions.png)

#### Step 4: User Creation Successful
1. After reviewing the settings, click **Create user**.
2. The user `NTI-Admin` is created successfully, and AWS provides the **Console sign-in URL** along with the credentials.
3. Download the `.csv` file containing the login details for safe keeping.

![User Created Successfully](User%20created%20successfully.png)


#### Step 5: Verification (Testing Billing Access)
1. Sign out of the Root Account.
2. Sign in as the IAM User (`NTI-Admin`) using the custom sign-in link or Account ID (`227270320998`).
3. Search for **Billing and Cost Management** in the search bar.
4. Verify that the IAM user can successfully access the billing home page and monitor usage.

![Billing Access Verification](Billing%20and%20Cost%20Management%20home.png)