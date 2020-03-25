See the [README](https://github.com/ff-gh/monorepo/blob/master/README.md) for more information.

# Monorepo Configuration

This project was developed and tested using the following:
* Jenkins docker image (pulled jenkins/jenkins:lts on 3/20/20 with Jenkins ver. 2.204.5): https://hub.docker.com/r/jenkins/jenkins
* Github repo: https://github.com/ff-gh/monorepo
* ngrok tunnel: https://ngrok.com/

General instructions:
1. a jenkins server with the mentioned docker image
2. create a github project with the code for the pipeline
3. use ngrok to create a tunnel of your local jenkins server
4. Use the ngrok url and create a github webhook to it (Example: `http://c2f1f559.ngrok.io/github-webhook/`)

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