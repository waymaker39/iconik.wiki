This code will allow facial recognition on the Iconik Platform via AWS Rekognition.

The following services are required:
- AWS Lambda (for running the python scripts)
- AWS Rekogniton (for doing the face indexing and searches)
- Iconik (can be a trial account)

Step 1

Create an AWS Account in any region (the free-tier credit is more than enough for testing).

Step 2

Create the Face Collection using the AWS CLI (can be done with the cloud console)

![image](https://user-images.githubusercontent.com/104440785/167251663-ecbf4613-7c92-4829-a737-73f704febd00.png)

Run the following command:

aws rekognition create-collection --collection-id "iconik-collection"\

Step 3

Create the Lambda functions with the python scripts in this repo






