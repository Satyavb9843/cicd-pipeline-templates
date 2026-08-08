# cicd-pipeline-templates

CI/CD pipeline templates using Jenkins and GitHub Actions for automated build, test, and deployment workflows.

## Overview

This repository collects reusable CI/CD pipeline definitions covering the most common delivery patterns: build-test-deploy for containerized apps, infrastructure validation, and multi-environment promotion (dev → staging → prod). Templates target both Jenkins (declarative pipelines) and GitHub Actions, with equivalents in AWS CodePipeline/CodeBuild for teams standardized on AWS-native tooling.

## Pipeline Stages

```
Checkout -> Lint/Static Analysis -> Unit Tests -> Build Artifact/Image
   -> Push to Registry -> Deploy to Staging -> Integration Tests
   -> Manual Approval -> Deploy to Production -> Post-Deploy Smoke Tests
```

## Jenkinsfile Example

```groovy
pipeline {
  agent any
  stages {
    stage('Build') {
      steps { sh 'docker build -t myapp:${GIT_COMMIT} .' }
    }
    stage('Test') {
      steps { sh 'pytest tests/' }
    }
    stage('Deploy to Staging') {
      steps { sh './deploy.sh staging' }
    }
    stage('Approval') {
      steps { input message: 'Deploy to production?' }
    }
    stage('Deploy to Production') {
      steps { sh './deploy.sh production' }
    }
  }
}
```

## GitHub Actions Example

```yaml
name: CI/CD Pipeline
on:
  push:
    branches: [main]
jobs:
  build-test-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .
      - name: Run tests
        run: pytest tests/
      - name: Deploy to staging
        run: ./deploy.sh staging
```

## Tech Stack

Jenkins · GitHub Actions · AWS CodePipeline · AWS CodeBuild
