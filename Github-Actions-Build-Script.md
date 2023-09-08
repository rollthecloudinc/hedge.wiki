```yaml
If you need to build multiple APIs, you can simply add multiple Bazel build commands in your workflow file. Here is an example:

name: Bazel Build and Deploy to AWS

on:
  push:
    branches: [ master ]

jobs:
  build_and_deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Set up Go 1.x
      uses: actions/setup-go@v2
      with:
        go-version: ^1.15
      id: go

    - name: Check out code into the Go module directory
      uses: actions/checkout@v2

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

    - name: Install Serverless Framework
      run: npm install -g serverless

    - name: Deploy to AWS using Serverless
      env:
        AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
        AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
      run: serverless deploy
```