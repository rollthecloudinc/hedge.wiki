**hedge-deploy.yaml**

todos:
* add local testing before deployment
  * Each lambda should be tested at least one test

Create new folder at top for test data json files to replicate api gateway input.

```yaml
name: Bazel Build and Deploy to AWS

on:
  push:
    branches: [ master ]

jobs:
  build_and_deploy:
    runs-on: ubuntu-latest

    steps:

    - name: Set up Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '14'

    - name: Set up Go 1.x
      uses: actions/setup-go@v2
      with:
        go-version: ^1.15
      id: go

    - name: Check out code into the Go module directory
      uses: actions/checkout@v2

    - name: Install Serverless Framework
      run: npm install -g serverless

    - name: Install Bazel
      run: |
        sudo apt-get install curl
        curl https://bazel.build/bazel-release.pub.gpg | sudo apt-key add -
        echo "deb [arch=amd64] https://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel.list
        sudo apt-get update && sudo apt-get install bazel

    - name: Bazel build //api/entity
      run: bazel build //api/entity

    - name: Bazel build //api/gov
      run: bazel build //api/gov

    - name: Bazel build //api/user
      run: bazel build //api/user

    - name: Bazel build //api/authorizer
      run: bazel build //api/authorizer

    - name: Bazel build //api/stream
      run: bazel build //api/stream

    - name: Test Serverless Framework function locally with API Gateway event
      run: sls invoke local -f hello -p event.json
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

    - name: Deploy to AWS using Serverless
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      run: serverless deploy
```

**hedge-test.yaml**

todos:
* Need to run test for each available region (prod only)

```yaml
name: Regression Test Hedge

on:
  push:
    branches: [ master ]

jobs:
  build_and_deploy:
    runs-on: ubuntu-latest

    steps:

    - name: Set up Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '14'

    - name: Install AWS SDK
      run: npm install aws-sdk

    - name: Authenticate with AWS Cognito
      env:
        AWS_REGION: 'your-aws-region'  # replace 'your-aws-region' with your AWS region
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        USER_POOL_ID: ${{ secrets.USER_POOL_ID }}
        CLIENT_ID: ${{ secrets.CLIENT_ID }}
      run: node bin/cognito_auth.js ${{ secrets.ADMIN_USERNAME }} ${{ secrets.ADMIN_PASSWORD }}
```

# Separate action to login to cognito

Sure, here's a simple example of a GitHub workflow that runs a Node.js script to authenticate with AWS Cognito and get a bearer token. This workflow uses GitHub's workflow_dispatch event, which allows you to manually trigger the workflow from GitHub's UI.

To use this workflow, you would need to add your AWS credentials, Cognito User Pool ID, and Cognito Client ID as secrets in your GitHub repository.

First, create a new file named cognito_auth.js in your repository and put the following content inside it:

```nodejs
const AWS = require('aws-sdk');
const cognitoidentityserviceprovider = new AWS.CognitoIdentityServiceProvider();

const poolData = {
  UserPoolId: process.env.USER_POOL_ID,
  ClientId: process.env.CLIENT_ID
};

const authDetails = {
  AuthFlow: 'ADMIN_USER_PASSWORD_AUTH',
  ClientId: poolData.ClientId,
  UserPoolId: poolData.UserPoolId,
  AuthParameters: {
    USERNAME: process.argv[2],
    PASSWORD: process.argv[3]
  }
};

cognitoidentityserviceprovider.adminInitiateAuth(authDetails, function(err, data) {
  if (err) {
    console.error(err);
  } else {
    console.log('Bearer token:', data.AuthenticationResult.IdToken);
  }
});
```

Then, create a new file named main.yml inside the .github/workflows directory in your repository and put the following content inside it:

```yaml
name: AWS Cognito Authentication

on:
  workflow_dispatch:
    inputs:
      username:
        description: 'Cognito username'
        required: true
      password:
        description: 'Cognito password'
        required: true

jobs:
  authenticate:
    runs-on: ubuntu-latest

    steps:
    - name: Check out code
      uses: actions/checkout@v2

    - name: Set up Node.js
      uses: actions/setup-node@v2
      with:
        node-version: '14'

    - name: Install AWS SDK
      run: npm install aws-sdk

    - name: Authenticate with AWS Cognito
      env:
        AWS_REGION: 'your-aws-region'  # replace 'your-aws-region' with your AWS region
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
        USER_POOL_ID: ${{ secrets.USER_POOL_ID }}
        CLIENT_ID: ${{ secrets.CLIENT_ID }}
      run: node cognito_auth.js ${{ github.event.inputs.username }} ${{ github.event.inputs.password }}
```

Replace 'your-aws-region' with your AWS region. This workflow can be triggered manually from the GitHub Actions tab in your repository. When triggering the workflow, you will be prompted to enter a username and password. The workflow will then run the Node.js script with these inputs and print out the bearer token.

-----

* .workflow
  * hedge-deploy.yaml
    * builds hedge
    * tests locally
    * deploys to aws
  * hedge-test.yaml (runs after hedge deploy) - uses http pie to verify endpoints using hedge-objects-dev and hedge-objects-prod