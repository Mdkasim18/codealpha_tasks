# CodeAlpha Jenkins Remoting Project

## Objective

Set up Jenkins Remoting by connecting a Jenkins Master node with a remote Jenkins Agent node and executing builds on the agent.

## Technologies Used

* AWS EC2
* Jenkins
* Java 21
* Jenkins Agent (Remoting)

## Architecture

Jenkins Master
|
v
Jenkins Agent

## Steps Performed

1. Created Jenkins Master EC2 instance.
2. Installed Java 21 and Jenkins.
3. Configured Jenkins dashboard.
4. Created Jenkins Agent EC2 instance.
5. Installed Java 21 on Agent.
6. Connected Agent to Jenkins using agent.jar.
7. Created a Jenkins Pipeline.
8. Executed pipeline on remote agent.
9. Verified successful build execution.

## Pipeline Output

The pipeline successfully executed on the remote Jenkins Agent and displayed:

* Hostname
* Current User
* Working Directory

## Result

Successfully implemented Jenkins Remoting with Master-Agent architecture and executed builds on a remote Jenkins Agent.
