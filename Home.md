Installing and Configuring Flux with GitHub
Introduction
This lab introduces the steps necessary for installing Flux and configuring it to work with a repository in GitHub. We'll need our own GitHub account to fork a sample repository, and this lab will spin up a Kubernetes cluster to enable us to install and configure Flux.
Create a GitHub Repository
The [ACloudGuru-Resources/content-gitops](https://github.com/ACloudGuru-Resources/content-gitops) repository is already online for us. Let's get into it and press the Fork button. Once the new repository is created, we'll use the credentials on the hands-on lab overview page to log into our Kubernetes master node as cloud_user.
Deploy Flux Into Your Cluster
Let's make sure Kubernetes is running, and that we have some nodes:
$ kubectl get nodes
Now let's make sure Flux is installed and running:
$ fluxctl version
We should get response of 1.25.4. Now let's take another look at our Kubernetes deployment:
$ kubectl get pods --all-namespaces
Create a namespace for Flux:
$ kubectl create namespace flux
This will let us make sure it got created:
$ kubectl get namespaces
Set the GHUSER environment variable, then check to make sure it was set:
$ export GHUSER=[Our GitHub Handle]
$ env | grep GH
Now we can deploy Flux, using the fluxctl command:
$ fluxctl install \
--git-user=${GHUSER} \
--git-email=${GHUSER}@users.noreply.github.com \
--git-url=git@github.com:${GHUSER}/content-gitops \
--git-path=namespaces,workloads \
--namespace=flux | kubectl apply -f -
You can safely ignore the Flux v1 is deprecated, please upgrade to v2 as soon as possible! warning.
Verify The Deployment and Obtain the RSA Key
Once that fluxctl command is finished running, we can verify:
$ kubectl get pods --all-namespaces
$ kubectl -n flux rollout status deployment/flux
Now we can get the Flux RSA key created by fluxctl:
$ fluxctl identity --k8s-fwd-ns flux
Copy that RSA key, and let's head back over to GitHub.
Implement the RSA Key in GitHub
In the GitHub user interface, make sure we're in our new repository and click on the Settings tab. In there, click Deploy keys, then click the Add deploy key button. We can give it a Title of something like GitOps Deploy Key, then paste the key we copied earlier down in the Key field. Check the Allow write access box, and then click Add key.
Use the fluxctl sync Command to Synchronize the Cluster with the Repository
Use fluxctl to sync the cluster with the new repository:
$ fluxctl sync --k8s-fwd-ns flux
Then check the existence of the lasample namespace:
$ kubectl get namespaces
Then check that the Nginx deployment is running:
$ kubectl get pods --namespace=lasample
We should see the deployment running, with two replicas.
Conclusion
We're finished. We've installed Flux and configured it to work with a Kubernetes cluster and a GitHub repository. Congratulations!









Operating and Troubleshooting Flux in a Kubernetes Cluster
Introduction
In this lab, you will learn about several Kubernetes and Flux commands that may prove useful when operating and troubleshooting Flux in other labs in the Hands-On GitOps course.
Solution
You will need a GitHub or GitLab account to complete the labs in this course. This lab utilizes an AWS Kubernetes cluster that is instantiated by the lab interface.
This lab follows a previous lab on how to install Flux in a Kubernetes cluster. See the Installing and Configuring Flux with GitHub or Installing and Configuring Flux with GitLab lab from the Hands-On GitOps course for information on how to install and set up Flux in your Kubernetes cluster.
1.	Log in to your GitHub account.
2.	Navigate to the [the content-gitops repository](https://github.com/ACloudGuru-Resources/content-gitops).
3.	Click the Fork button. This will create (and take you to) a new fork in your own repository.
Analyze The YAML Used To Install Flux
1.	Connect to your Cloud Server Kube Master.
2.	Set your GHUSER variable:
3.	GHUSER=your_github_user
4.	To display the output of the fluxctl command, enter the following:
5.	fluxctl install \
6.	--git-user=${GHUSER} \
7.	--git-email=${GHUSER}@users.noreply.github.com \
8.	--git-url=git@github.com:${GHUSER}/content-gitops \
9.	--git-path=namespaces,production \
10.	--namespace=flux
11.	To pipe the output to kubectl command with apply -f:
12.	fluxctl install \
13.	--git-user=${GHUSER} \
14.	--git-email=${GHUSER}@users.noreply.github.com \
15.	--git-url=git@github.com:${GHUSER}/content-gitops \
16.	--git-path=namespaces,production \
17.	--namespace=flux | kubectl apply -f -
18.	To see the same output in a formatted way, navigate to the Flux_Install_Yaml.md file within the docs directory of the [course repo](https://github.com/ACloudGuru-Resources/content-gitops/blob/master/docs/Flux_Install_Yaml.md).
Display the Log Produced by the fluxd Daemon
1.	To display the log produced by the fluxd daemon running as a Deployment in your cluster, enter the following command:
2.	kubectl -n flux logs deployment/flux
Display Details about the flux Pod Running
1.	To obtain your unique Pod name, enter the following command:
2.	kubectl -n flux get pods
3.	Copy the unique Pod name to your clipboard.
4.	To display details about the Pod deployed in your cluster, enter the following command, along with your copied Pod name:
5.	kubectl -n flux describe pod [your flux pod name here]
Conclusion
Congratulations — you've completed this hands-on lab!


Using Pull Requests For Release Gating
Introduction
This lab introduces GitHub Actions workflow, and challenges us to build and push a container to Docker Hub. The application container may then be deployed to Kubernetes clusters via Flux and the required deployment YAML.
Prerequisites
We need our own GitHub and Docker Hub accounts. In our Docker Hub account, we'll need a repository that we can push to from GitHub.
The Scenario
Our manager is interested in using Flux to synchronize a Kubernetes Cluster with Kubernetes Manifests stored in a GitHub Repo. The Development organization needs to push releases of their application up to Docker Hub, so that they can be deployed by Flux. The team would like us to set up a repository with the YAML required to use GitHub Actions Workflow to build the container, tag it, and push it to Docker Hub.
Fork the linuxacademycontent-gitops Repo in GitHub
Let's log into our GitHub account, and go to [the content-gitops repository](https://github.com/ACloudGuru-Resources/content-gitops). Click the Fork button, and we'll land in a new fork in our own repository. We need to enable the workflow, so click on the Actions tab, then hit the green I understand my workflows, go ahead and run them button.
Create a Docker Hub Repository
In our Docker Hub account, we need to have a repository set up that we'll be pushing container images to. What we'll need from this on the Github end are our Docker username, password, and repository name.
Edit the Workflow to Push Your Container Images to the Docker Hub Registry
In the GitHub repository, get into the .github/workflows directory and click on the pythonapp.yml file in there. Click the pencil icon to edit it. We need to alter the last section:
        cd ./python
        docker login --username=cloud_user --password=${{ secrets.DOCKERPW }}
        docker image build -t cloud_user/gitops:hellov1.0 .
        docker push cloud_user/gitops:hellov1.0
We have to change the login information, the username (cloud_user here) and make sure the path is correct in the image build and docker push lines. We've also got to decide what we want to give this for a tag. Currently it's 1.0, but if we've already got images sitting in our repository, we'd want to bump that up to something higher like 1.1 or 1.2. It will depend on the newest version that's already up there.
Now press the Start commit button, then the Commit changes button.
With that finished, we have to make a change to that application. Navigate (in GitHub) to content-gitops/python and click on the app.py file. Edit the file, and change this:
return "Hello World!"
to something like this:
return "Hello ACG Students!"
When we scroll down and click Commit changes, it creates an event on a push. If we go to the Actions tab, we should see that an instance of the workflow has now fired. If we click on that event, we can watch the process live.
It will fail now, because we haven't set a secret yet. Let's set one up now.
Click on the Settings tab, then Secrets in the left-hand menu, and then Add a new secret. Give the secret a name (DOCKERPW is a good idea, since that's how it's referred to in pythonapp.yml), and then enter the password for the Docker Hub account owning the repository that we're pushing to. Click the green Add secret button.
Once that's done, we can head back into app.py and make a new change. We'll edit that same line we did before so that now it says:
return "Hello ACG Students Again!"
Click the Commit changes button again, and watch the execution in the same place we watched the failure. This one should succeed though.
Now let's go back to our Docker Hub browser tab, and refresh the page. Our new hellov1.x should be sitting there (where x is whatever we specified in pythonapp.yml).
Change The Python Application And Open A Pull Request
Instead of things firing off on push event, we want it to happen on a pull request. Edit pythonapp.yml again, and change the lines:
on:
  push:
    paths:
    - 'python/*'
We have to change push to pull:
on:
  pull_request:
    paths:
    - 'python/*'
Now we're going to create a feature branch, so back out at the main GitHub content-gitops page (ours, the one we've been working with, not the Linux Academy one) click on the Branch master dropdown. Put feature branch in the text box, and click on Create branch: feature branch. We'll be dumped into that new branch.
Get into this branch's app.py and change it. Make that line with hello read like this now:
return "Hello ACG Student!"
Commit the changes.
Now get back into the master branch, out in the main content-gitops directory, and we've got a new green button, Compare & pull request. Click on it to start a pull request. On the next screen, there are a couple of dropdowns. The first is where we're pulling to, which we want to be our own master branch (the one in our content-gitops repository, not the Linux Academy one). The second should be the feature branch. As long as we get a green "Able to merge" note, we're good to go. Put a comment in there (something like Create Pull Request for Lab Demo), and we can click on Create pull request.
Out in the Pull requests tab, once we have no conflicts and all tests have passed, we can click on Merge pull request, and then Confirm merge. We'll get a message telling us it's safe to delete the feature branch.
If we look up in our Actions tab, we'll see the pull request fired off the application build. Further, if we go look in our Docker Hub repository page (and refresh it), we'll see that the new build got updated.
What about Flux?
So far, what we've done is essentially set up communication between Github and a Docker Hub repositories. We configured Github to send a rebuilt app.py to Docker Hub in a couple of scenarios, a push or a pull request.
But our manager wants to use Flux, and we haven't touched it. We're not going to either, but we are going to get ready for it.
Let's head into the docs folder in our master branch. In there is a Sample_YAML.md. Click on that to get it open. Grab the code under the The following is a YAML file to create a deployment of the sample Python Application. line.
Now navigate to the repository's workloads directory. Click the Create new file button. Name it hello.yaml, and paste that code we copied. Now we can set our version number correctly. The last line of code ends in hellov1.0. Set that 1.0 to our current version and click Commit new file.
Flux, if it was set up and running, would see this new version, and then deploy the new container to a Kubernetes cluster.
Conclusion
We'll worry about Flux later. For now, we are finished. Congratulations on getting the lab completed.
Deploying Applications with GitHub Actions Workflow and Flux
Introduction
This hands-on lab challenges the student to implement Flux within a GitHub environment, taking into account the need to deploy applications into development, test, and production environments. This lab challenges the student to set up Kubernetes YAML to deploy workloads into a QA and Production Cluster.
To complete this lab the student must have their own GitHub or GitLab account and be able to set up a repository with the required YAML files. The student should also be familiar with the installation and configuration of Flux, which is covered in a prior lab as part of the GitOps course.
Prerequisites
We need our own GitHub and Docker Hub accounts. In our Docker Hub account, we'll need a repository that we can push to from GitHub.
We'll also need to create fork of [the content-gitops repository](https://github.com/ACloudGuru-Resources/content-gitops) in our own GitHub account.
The Scenario
Our manager is impressed with Flux and wants to expand the proof-of-concept work we are doing beyond using Flux on a development server. He has asked us to set up a demo for some of the Operations and Engineering team, to show how Flux can be used to promote workloads from Development to Test and Production environments.
Fork or Create a GitHub Repository
We'll have to set up a repository for this lab. Let's fork [the ACloudGuru-Resources/content-gitops repository](https://github.com/ACloudGuru-Resources/content-gitops) using our own GitHub account.
Create the Hello YAML in a Folder Called qa
First let's navigate into the workloads directory of our fork, and open up hello.yml. Copy that whole file's contents to the clipboard, then navigate back out to the main content-gitops directory. Click the Create new file button. In the Name your file box, we're actually going to create a new directory in addition to the file, so type qa/. The forward slash will make it a directory, and we'll get another box to type the filename in. We'll call this file hello.yaml, and paste the contents of the hello.yml we copied earlier into it:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
  namespace: lasample
  labels:
    app: hello
spec:
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
      - name: hello
        image: acgtes/gitops:hellov1.1
The hello.yml we copied from may have a different version number, so pay attention here and make sure we set it to hellov1.1 in this new file. Click Commit new file.
Create the Hello YAML in a Folder Called production
Navigate back to the main content-gitops directory, and let's repeat this procedure, but making a production instead of qa folder. Click the Create new file button. In the Name your file box, type production/, then type hello.yaml in the second box that appears after we type the slash character. Paste the same content into this file that we pasted into the qa directory's file with the same name.
Click Commit new file.
Deploy the Flux Daemon and Configure It To Scan the qa Folder
Logging In
We've got to use the login credentials for cloud_user, and get logged into our Kubernetes master node with SSH.
Inspect the Environment
Just to see what we've got running, as far as Kubernetes goes, let's execute these commands:
$ kubectl get nodes
$ kubectl get pods --all-namespaces
We should see three nodes (one master) and several running namespaces. Now we can install Flux.
Deploying Flux
First, let's create a namespace, and call it flux:
$ kubectl create namespace flux
Now we can set the GHUSER Environment variable to our GitHub username:
$ export GHUSER=[Our username here]
Deploy Flux, but notice that we are scanning the qa folder not the workloads folder:
$ fluxctl install \
--git-user=${GHUSER} \
--git-email=${GHUSER}@users.noreply.github.com \
--git-url=git@github.com:${GHUSER}/content-gitops \
--git-path=namespaces,qa \
--namespace=flux | kubectl apply -f -
If we run another kubectl get pods --all-namespaces, we should see a couple of flux pods running.
Giving Flux Permissions
We've got to give this instance of Flux read and write permissions on our repository. Let's get our RSA key with this command:
$ fluxctl identity --k8s-fwd-ns flux
Copy the output, then let's get back into GitHub with a web browser.
Implement the RSA Key in GitHub
In the GitHub user interface, make sure we're in our new repository, and click on the Settings tab. In there, click Deploy keys, then click the Add deploy key button. We can give it a Title of qa, then paste the key we copied earlier down in the Key field. Check the Allow write access box, and click Add key.
Setting an Environment Variable
Set the environment variable for the fluxctl command:
$ export FLUX_FORWARD_NAMESPACE=flux
Use fluxctl to examine the deployed container images:
$ fluxctl list-workloads --all-namespaces
We should see our hello image running, and that it's at version 1.1.
Implement a New Version
Change the Version Number
We've just been informed that our development team has released version 1.2 of the hello application. We need to get that in sync with the qa server. So let's head back into GitHub, navigate to the content-gitops/qa directory, and click on our hello.yaml file. Edit it (by clicking on the pencil button) and change version in the last line from 1.1 to 1.2. Click on the Commit changes button and then head back into the terminal we have open.
Synchronize with Flux
On the Kubernetes server, let's run a command to pull the new version into our cluster:
$ fluxctl sync --k8s-fwd-ns flux
Check to see if it came, with this:
$ fluxctl list-workloads --all-namespaces
We should see that the hello container is now at version 1.2.
Another Scenario -- A Production Server
We've got a group of production engineers, and they want to expand the server that they already have running. This will be pretty much the same process.
Clean the Slate
Let's start off by getting rid of our Flux install, and the lasample namespace:
$ kubectl delete namespace flux
$ kubectl delete namespace lasample
Now let's take another look at what's still running:
$ kubectl get pods --all-namespaces
Things should look like they did the first time we ever ran that command in this environment.
Install Flux
We'll set up the namespace again:
$ kubectl create namespace flux
We're going to deploy Flux again, but we are going to change the folder that it scans. Instead of qa, like we did earlier, we're going to have it scan a production folder. So let's run this on our Kubernetes server:
$ fluxctl install \
--git-user=${GHUSER} \
--git-email=${GHUSER}@users.noreply.github.com \
--git-url=git@github.com:${GHUSER}/content-gitops \
--git-path=namespaces,production \
--namespace=flux | kubectl apply -f -
Giving Flux Permissions
We've got to create another deploy key for this instance of Flux. Get it by running this:
$ fluxctl identity
Copy the output, and head back into GitHub.
Once in the GitHub user interface, click on the Settings tab. In there, click Deploy keys, then click the Add deploy key button. We can give it a Title of production, then paste the key we copied earlier down in the Key field. Check the Allow write access box, and then click Add key.
In the production folder, open up hello.yaml. Look down at the bottom, and note the version, 1.1.
Sync Flux
Back in the command line we've got open, let's pull to our cluster:
fluxctl sync
Now let's list the workloads in the lasample namespace:
fluxctl list-workloads -n lasample
We should see our hello container running, at version 1.1.
Change Versions
Back in our GitHub repository (in hello.yaml that's in the production directory) let's change the version to 1.2 on the last line of the file. Click the pencil icon and then change hellov1.1 at the end of the last line to hellov1.2. Click the Commit changes button below.
Implement the Change
Now we can update the container back in the terminal we have open. Let's sync things again:
fluxctl sync
List the workloads in the lasample namespace again:
fluxctl list-workloads -n lasample
This time we should see our hello container running, but at version 1.2.
Conclusion
Congratulations on completing this hands-on lab!