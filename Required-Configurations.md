The `project-service` relies on an S3 bucket to store and read screenshots and data models from. The service **WILL NOT** start unless an S3 bucket and the credentials required to access it are provided. Be aware that AWS changes its UI frequently and neglects to update its documentation accordingly. So the process below might differ slightly. Keep a text file open to temporarily store necessary information into.

S3 buckets allow for static data to be stored in the cloud via AWS. To create a bucket, first [create an AWS account](https://aws.amazon.com/) or log in to an existing account. While it might be easy to simply create an S3 bucket with default settings under root or another IAM (policy managed) user with full permissions, this is ill advised because a compromise to the account credentials would leave other data and information open to anyone with them. Thus, the following steps detail the added precautions required to restrict access so that even if the credentials are compromised, the only data lost will be whatever exists only in the S3 bucket used by `project-service`.

## Creating an S3 Bucket

1. Search for `S3` under `Services` in the upper left.
2. Select `Create New Bucket`.
3. Provide a unique name for the bucket. Leave the region as default.
4. Leave the defaults for the other pages. If `Block all public access` on the `Set Permissions` page is not checked, be sure to check it.
5. Review and create the bucket.
6. Copy the bucket's ARN by selecting the checkbox beside its name and clicking `Copy bucket ARN`.

## Creating a New Policy

1. Click the drop-down menu with your username on it that's next to the bell icon.
2. Select `My Security Credentials`
3. Click the `x` in the upper left hand corner if a popup appears and select`Policies` on the left sidebar.
4. Click the blue `Add Policy` button.
5. Select `Add existing policies directly` and then `Create Policy`.
6. For `Choose a Service` choose S3
7. Under `Actions` select `All S3 actions (s3:*)`.
   1. **Note:** Instead of choosing all actions, it is probably better to be more granular with permissions. However, since this is purely a testing environment, selecting all actions is fine. However, when ready for production, it's strongly advised to add additional restrictions.
8. Under `Resources` select `Add ARN` under `Bucket`. A prompt will appear asking for the bucket name and its ARN. If you do not have an S3 bucket, you'll need to [create one](https://github.com/Revature-RPM/project-service/wiki/_new#creating-an-s3-bucket). The ARN of the bucket will be required. If you don't have the ARN copied, follow the sub-bullets. Otherwise, jump to step 9.
   1. Navigate to the S3 service page (make a new tab so your progress above will be saved).
   2. Click the check box beside the bucket being used for RPM's development.
   3. In the sidebar that appears, click `Copy Bucket ARN` and paste it into a text file.
9. Copy the ARN into `Specify ARN for bucket`. The bucket's name should automatically populate.
10. Select `Review Policy`
11. Provide a sensible name for the policy. If desired, add a description. 
12. Select `Create Policy`.

## Creating a New User

Using root or even an IAM user with significant access rights is a security risk. If compromised, a malicious actor could access other services and quickly rack up charges on your account. Therefore, it's much safer to create a separate user with locked down privileges.

1. Click the drop-down menu with your username on it that's next to the bell icon.
2. Select `My Security Credentials`
3. Click on `Getting started with IAM users` if a popup appears or `Users` on the left hand side.
4. Click the blue `Add user` button.
5. Provide a sensible name for the user and check **only** the `Programmatic access` check box.
6. Select `Attach existing policies directly`.
7. Search for the policy you created in the previous section and add it.
8. Click next and leave the tag page as its default.
9. Review and create the user.
10. **Important:** Copy the access key ID and secret access key or download the CSV file (contains both values in columns two and three, respectively).
11. Close the account creation page.

## Creating credentials.properties

The `credentials.properties` must be created under `src/main/resources` and contains credentials and bucket information for accessing the S3 bucket through the AWS SDK. It should have the following lines,
```
ACCESS_KEY_ID=
SECRET_ACCESS_KEY=
BUCKET_NAME=
BUCKET_REGION=
S3_ENDPOINT=
```
The lines with equal signs that lack values on the right must have values added to them. Fill out the corresponding information without any quotes. Simply copy the value directly to the right of the equal sign with no space. The bucket's region will be displayed on the main S3 service page under `Region`. However, the text found there is not valid. The necessary region and endpoint can be found under the [Amazon Simple Storage Service](https://docs.aws.amazon.com/general/latest/gr/rande.html#s3_region) section of the AWS Service Endpoints page in the [AWS General Reference](https://docs.aws.amazon.com/general/latest/gr/Welcome.html) documentation.

