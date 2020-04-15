See the [README](https://github.com/ff-gh/monorepo/blob/master/README.md) for more information.

# Monorepo Configuration

This project was developed and tested using the following:
* Jenkins docker image (pulled jenkins/jenkins:lts on 3/20/20): https://hub.docker.com/r/jenkins/jenkins
* Github repo: https://github.com/frnfts/monorepo/wiki
* ngrok tunnel: https://ngrok.com/

General instructions:
1. a jenkins server with the mentioned docker image
2. create a github project with the code for the pipeline
3. use ngrok to create a tunnel of your local jenkins server
4. Use the ngrok url and create a github webhook to it (Example: `http://c2f1f559.ngrok.io/github-webhook/`)

# Jenkins version & plugins

Using the jenkins/jenkins:lts container image, install the recommended plugins and the `Pipeline Utility Steps` plugin (to support `findFiles()` in the scripted version). 

<details>
  <summary>Show full list of plugins and their versions</summary>

> * Display URL API (display-url-api): 2.3.2
> * Apache HttpComponents Client 4.x API Plugin (apache-httpcomponents-client-4-api): 4.5.10-2.0
> * Timestamper (timestamper): 1.11.2
> * Pipeline: Multibranch (workflow-multibranch): 2.21
> * Authentication Tokens API Plugin (authentication-tokens): 1.3
> * Token Macro Plugin (token-macro): 2.12
> * Pipeline: Build Step (pipeline-build-step): 2.12
> * Lockable Resources plugin (lockable-resources): 2.7
> * Jackson 2 API Plugin (jackson2-api): 2.10.3
> * Branch API Plugin (branch-api): 2.5.5
> * JavaScript GUI Lib: jQuery bundles (jQuery and jQuery UI) plugin (jquery-detached): 1.2.1
> * SSH Credentials Plugin (ssh-credentials): 1.18.1
> * Durable Task Plugin (durable-task): 1.34
> * Plain Credentials Plugin (plain-credentials): 1.7
> * Pipeline: SCM Step (workflow-scm-step): 2.10
> * GIT server Plugin (git-server): 1.9
> * LDAP Plugin (ldap): 1.21
> * JavaScript GUI Lib: Moment.js bundle plugin (momentjs): 1.1.1
> * Pipeline: Model API (pipeline-model-api): 1.6.0
> * Mailer Plugin (mailer): 1.30
> * Ant Plugin (ant): 1.11
> * Pipeline: Shared Groovy Libraries (workflow-cps-global-lib): 2.16
> * Script Security Plugin (script-security): 1.71
> * JUnit Plugin (junit): 1.28
> * Build Timeout (build-timeout): 1.19.1
> * Credentials Binding Plugin (credentials-binding): 1.21
> * Pipeline: Stage Tags Metadata (pipeline-stage-tags-metadata): 1.6.0
> * Email Extension Plugin (email-ext): 2.69
> * Docker Commons Plugin (docker-commons): 1.16
> * Pipeline: Declarative Agent API (pipeline-model-declarative-agent): 1.1.1
> * OWASP Markup Formatter Plugin (antisamy-markup-formatter): 1.8
> * Pipeline: Milestone Step (pipeline-milestone-step): 1.3.1
> * Gradle Plugin (gradle): 1.36
> * Workspace Cleanup Plugin (ws-cleanup): 0.38
> * Matrix Project Plugin (matrix-project): 1.14
> * bouncycastle API Plugin (bouncycastle-api): 2.18
> * Pipeline: Groovy (workflow-cps): 2.80
> * JavaScript GUI Lib: Handlebars bundle plugin (handlebars): 1.1.1
> * Matrix Authorization Strategy Plugin (matrix-auth): 2.5
> * GitHub Branch Source Plugin (github-branch-source): 2.6.0
> * Docker Pipeline (docker-workflow): 1.23
> * Pipeline: Stage View Plugin (pipeline-stage-view): 2.13
> * Subversion Plug-in (subversion): 2.13.1
> * Folders Plugin (cloudbees-folder): 6.11.1
> * SCM API Plugin (scm-api): 2.6.3
> * Pipeline: Declarative Extension Points API (pipeline-model-extensions): 1.6.0
> * Command Agent Launcher Plugin (command-launcher): 1.4
> * PAM Authentication plugin (pam-auth): 1.6
> * Pipeline: Supporting APIs (workflow-support): 3.4
> * Pipeline: Declarative (pipeline-model-definition): 1.6.0
> * Resource Disposer Plugin (resource-disposer): 0.14
> * Pipeline: API (workflow-api): 2.40
> * GitHub plugin (github): 1.29.5
> * GitHub API Plugin (github-api): 1.106
> * Pipeline: Stage Step (pipeline-stage-step): 2.3
> * Credentials Plugin (credentials): 2.3.4
> * SSH Build Agents plugin (ssh-slaves): 1.31.1
> * JavaScript GUI Lib: ACE Editor bundle plugin (ace-editor): 1.1
> * Pipeline: REST API Plugin (pipeline-rest-api): 2.13
> * Trilead API Plugin (trilead-api): 1.0.6
> * Pipeline (workflow-aggregator): 2.6
> * Git plugin (git): 4.2.2
> * Pipeline: Input Step (pipeline-input-step): 2.11
> * Git client plugin (git-client): 3.2.1
> * Pipeline: Step API (workflow-step-api): 2.22
> * JSch dependency plugin (jsch): 0.1.55.2
> * Oracle Java SE Development Kit Installer Plugin (jdk-tool): 1.4
> * Pipeline Graph Analysis Plugin (pipeline-graph-analysis): 1.10
> * Pipeline: Nodes and Processes (workflow-durable-task-step): 2.35
> * Structs Plugin (structs): 1.20
> * MapDB API Plugin (mapdb-api): 1.0.9.0
> * Pipeline: GitHub Groovy Libraries (pipeline-github-lib): 1.0
> * Pipeline: Basic Steps (workflow-basic-steps): 2.19
> * Pipeline: Job (workflow-job): 2.37
> * Pipeline Utility Steps (pipeline-utility-steps): 2.5.0
</details>

# Jenkins configurations screenshots

## Github webhook configuration

![github webhook](https://user-images.githubusercontent.com/62441761/77563217-5ac1f880-6e97-11ea-94b7-ebf5dd6905ac.png)

## monorepo folder

![monorepo folder](https://user-images.githubusercontent.com/62441761/77558485-5abefa00-6e91-11ea-80d8-bec442277254.png)

## monorepo contents

![monorepo contents](https://user-images.githubusercontent.com/62441761/77560845-53e5b680-6e94-11ea-8ca9-94516e0fdd17.png)

## githandler multibranch pipeline configuration

![githandler configuration 1](https://user-images.githubusercontent.com/62441761/77560850-5516e380-6e94-11ea-82ef-9abdf26713e5.png)

![githandler configuration 2](https://user-images.githubusercontent.com/62441761/77561058-96a78e80-6e94-11ea-8122-79796e06706c.png)

![githandler configuration 3](https://user-images.githubusercontent.com/62441761/77561188-c48cd300-6e94-11ea-88af-0ba83d661d73.png)

## project1 multibranch pipeline configuration

![project1 configuration 1](https://user-images.githubusercontent.com/62441761/77561441-12094000-6e95-11ea-845c-1ce311cdb755.png)

![project1 configuration 2](https://user-images.githubusercontent.com/62441761/77561529-3533ef80-6e95-11ea-8bcf-4795df7e9001.png)

![project1 configuration 3](https://user-images.githubusercontent.com/62441761/77561640-585e9f00-6e95-11ea-910f-666a70cde173.png)

Note: For project2 and project3, follow the same configurations as project1 but modify the Build Configuration > Mode > Script Path to `project2/Jenkinsfile` and `project3/Jenkinsfile` respectively.

Note: Ensure the Project Repository points to the github repository where you configured the webhook.

## githandler pipeline

![githandler pipeline](https://user-images.githubusercontent.com/62441761/77562276-31549d00-6e96-11ea-9671-96215f16adb8.png)

## project pipeline

![project1 pipeline](https://user-images.githubusercontent.com/62441761/77562414-5e08b480-6e96-11ea-9fa3-e67a58857c2d.png)