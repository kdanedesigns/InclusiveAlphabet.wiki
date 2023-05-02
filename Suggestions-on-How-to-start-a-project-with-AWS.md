Run a Serverless Hello with AWS Lambda
https://aws.amazon.com/getting-started/hands-on/run-serverless-code/

Quick Start Guide
https://github.com/aws-quickstart/quickstart-git2s3

Contribute to CrimsonPinnacle/cloud-labs development by creating an account on GitHub
https://github.com/CrimsonPinnacle/cloud-labs/tree/main/compute-labs/aws

Connect your GIT repository to Amazon S3
https://aws.amazon.com/about-aws/whats-new/2017/09/connect-your-git-repository-to-amazon-s3-and-aws-services-using-webhooks-and-new-quick-start/

1.  Create a new Lambda function in the AWS management console and configure it to trigger when an object is created or updated in your S3 bucket.

2. In the Lambda function, write the code to handle the incoming data from S3 and perform any necessary processing. You can use the AWS SDK for JavaScript to interact with S3 and other AWS services.

3. Create an API Gateway in the AWS management console and create a new REST API.

4. Create a new resource in the API Gateway and create a new POST method for that resource.

5. In the method's integration request, set the integration type to Lambda Function and select the Lambda function you created earlier.

6. Deploy the API Gateway to a stage.

7. From your front-end code, make a post request to the API Gateway endpoint with the data you want to upload to S3.
The API Gateway will trigger your Lambda function, which will process the data and store it in S3.