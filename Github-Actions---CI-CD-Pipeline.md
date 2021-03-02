# Github Actions


GitHub Actions are `Event-driven`, meaning that you can run a series of commands after a specified event has occurred. 

It lets us run `Shell commands` against our repo code using `GH's cloud` infrastructure and is triggered on an event, like a commit, a PR or on a schedule.

For example, every time someone creates a pull request for a repository, you can automatically run a command that executes a `Software testing/linting/building` etc script.

* GitHub Actions allows us to define workflows that will run based on their associated conditions. 
* Every repository can contain multiple workflows that trigger different jobs based on different events. 
* GitHub on every trigger picks all YAML files in `.github/workflows/` and executes the required workflows. 
* If a workflow ends abruptly, then the action is marked as a failure, else success.


***


There are two phases for the entire process: 

* CI - `Continuous Integration`  - An automated way to keep development moving fast without breaking our application.
* CD - `Continuous Deployment` - CD (continuous delivery) picks up where CI ends. CD `Automates the delivery` of our applications to the selected environments.


## Set of Requirements:

* On every pull request on the master branch, execute all tests/lint etc. [CI]
* On every push on the develop branch, distribute our Android application via Firebase app distribution or make a build and upload as artifacts. [CD]
* On every push on the alpha branch, publish an alpha release of our application via Google Play Console [CD]
* On every push on the main branch, publish a beta release of our application via Google Play Console [CD]

***

## Continuous Integration:

The `"Continuous"` part is automation to run the pipeline on every push and Pull Request.

The `"Integration"` part of the name is about testing your code or passing through quality checks. Typically you'd take commands you run locally and run them in a remote service.

For example:

- Super Linter configuration on main action workflow
- Code linter checks like - check style formatting, security checks, code coverage, functional tests
- CI using GitHub Actions offers workflows that can build the code in your repository and run your tests

***


### How to create a GitHub actions:

1. In your repository, create the `.github/workflows/` directory to store your workflow files.
2. In the `.github/workflows/` directory, create a new file called `sample.yml` and add the below code.

```
name: CI-Workflow # Name of workflow, will be shown on Actions of GH

on:
  # Trigger the workflow on push or pull request,
  # but only for the master branch
  pull_request:
    branches:
      - master
    paths:
      - 'src/components/**.*' # Trigger only if changes made on this path
  push:
    branches:
      - master
    tag:
      - v2.*

jobs:
  # Name of Job shown in this workflow
  install-lint-test:
    runs-on: macos-latest

    # Steps represent a sequence of tasks that will be executed as part of the job
    steps:
    - name: Checkout # These names are basically alias for the actions
      uses: actions/checkout@v1
    
    - name: Setup-Node
      uses: actions/setup-node@v1

    # # - uses: c-hive/gha-yarn-cache@v1 # Used for caching the dependencies

    - name: Install JS dependencies
      run: npm install

    - name: EsLint Checks
      run: npm run lint
    
    - name: Testcase Checks
      run: npm run test
```

3. Commit these changes and push them to your GitHub repository.

***


### Some Terminology:

**Workflow** - 
* A workflow is a configurable automated process made up of one or more jobs. You must create a `YML/YAML file` to define your workflow configuration.
* It can contains `Multiple Jobs` - Executed by Events(Like pushing the code , committing the code to repo) in parallel or sequential manner.

**On** - Name of the GitHub event that triggers the workflow, for e.g - Push, Pull-request etc.

**Step** - Individual task like - Install node or running some lint/test command

**Actions** - 
- Plain commands that combines to step to create a job.
- Smallest portable building block of a workflow.

**Runner** - A runner is a server that has the GitHub Actions runner application installed - [`macos-latest`, `ubuntu-latest`, `window-latest`]


> This wraps up our CI workflow. This workflow will make our application more scalable in terms of code quality as any code that is merged in our repo will be passing through our quality checks.


***


## Continuous Deployment(CD):
 
In our CD pipelines, we will begin with building our apps, uploading artifacts and publishing them as per our requirements.

- Add a new job on same yml file for continuity or 
- Make a separate file(yml format) depending on your use-case.

```
name: CD-Workflow

on:
  push:
    branches: [ master ]
  workflow_dispatch # Will provide the Manual trigger options in actions tab for this workflow.

jobs:
 build-android:
    runs-on: macos-latest
    steps: 
      - uses: actions/checkout@v2
      - name: Install npm dependencies
        run: |
          npm install
      - name: Build Android Release
        run: |
          cd android && ./gradlew assembleRelease -PMYAPP_UPLOAD_STORE_PASSWORD='${{ secrets.KEYSTORE_PASSWORD }}' -PMYAPP_UPLOAD_KEY_PASSWORD='${{ secrets.KEYSTORE_PASSWORD }}'
      - name: Upload Artifact
        uses: actions/upload-artifact@v1
        with:
          name: app-release.apk
          path: android/app/build/outputs/apk/release/
```

***


### References: 

* [Automate React Native builds with GitHub Actions](https://blog.usejournal.com/automate-react-native-builds-with-github-actions-af54212d26dc)
* [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflow-syntax-for-github-actions)
* [React Native CI/CD using GitHub Actions](https://blog.logrocket.com/react-native-ci-cd-using-github-actions/)

