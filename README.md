<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up a Web App in the Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-vscode)

**Author:** Hussain Ashfaque  
**Email:** nain.ashee@gmail.com

---

## Set Up a Web App Using AWS and VS Code

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-vscode_7a1de541)

---

## Introducing Today's Project!

In this project, I’ll demonstrate how to host a web app using AWS and a tool called VS Code. The goal is to learn the basics of the CI/CD pipeline by deploying a web app on EC2 and getting hands-on experience with VS Code.

### Key tools and concepts

Services I used were Amazon EC2 for hosting and running my virtual server, IAM for managing secure user access, and VS Code for connecting remotely and editing files on my EC2 instance.

Key concepts I learnt include how to launch and configure an EC2 instance, connect securely using SSH key pairs, and manage permissions. I also learned how to install and use Apache Maven and Amazon Corretto (Java) to build and manage a web app. Additionally, I gained hands-on experience with deploying code in the cloud, understanding file structures in a Maven project (like src, webapp, and pom.xml), and using VS Code’s Remote SSH extension for cloud development.

### Project reflection

One thing I didn’t expect in this project was how many small configuration details go into setting up an EC2 instance and connecting to it. I initially thought it would be a simple one-click process, but I learned how important things like SSH keys, security groups, and network settings are. It was challenging at first, but it gave me a deeper understanding of how cloud infrastructure and secure connections actually work behind the scenes.

This project took me approximately two to three days to complete, including setup, troubleshooting, and deployment.

The most challenging part was configuring the EC2 instance and connecting to it using SSH, especially when dealing with key pair permissions and security group settings. It really tested my understanding of cloud networking and access control.

It was most rewarding to see everything come together — successfully running the Maven web app on the EC2 instance and accessing it remotely through VS Code. That moment made all the setup and debugging feel worthwhile because I could see my work running live on the cloud.

This project is part one of a series of DevOps projects where I’m learning how to build a full CI/CD pipeline. I’ll be working on the next project — Connect a GitHub Repo with AWS — within the next few days. In that project, I’ll focus on automating deployments by linking my GitHub repository to AWS, so every code change can be built and deployed automatically.

---

## Launching an EC2 instance

I launched an EC2 instance to create a virtual server in the cloud that acts as the backbone of my project. This instance provides the compute resources needed to host and run the website, allowing me to deploy applications, configure services, and manage them remotely — just like I would on a physical machine, but with the scalability and flexibility of AWS.

### I also enabled SSH

SSH (Secure Shell) is a network protocol used to securely connect to remote systems over an encrypted connection. It ensures that only authorized users can access the instance. I enabled SSH so that when I connect to my EC2 instance, the server can verify my identity using the private key from my key pair — confirming that I’m an authorized user.

### Key pairs

A key pair is a set of security credentials used to securely connect to an EC2 instance. It consists of a public key that AWS stores and a private key file that you download and keep safe. The private key is used to authenticate your access to the instance via SSH, ensuring that only authorized users can connect.

After creating my key pair, AWS downloaded a .pem file to my computer. This file contains my private key, which uses RSA encryption. I’ll use this key to securely connect to my EC2 instance through SSH.

---

## Set up VS Code

Visual Studio Code (VS Code) is a lightweight yet powerful source-code editor developed by Microsoft. It supports many programming languages and includes features like syntax highlighting, debugging, version control (Git), and integrated terminals. Developers use it to write, edit, and manage code efficiently — both locally and on remote servers like AWS EC2.

I installed VS Code to use its built-in terminal, which allows me to securely SSH into my EC2 instance directly from my local computer. This way, I can manage and configure the server without needing to use the AWS Management Console or web portal.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-vscode_53d05e68)

---

## My first terminal commands

A terminal is a program we use to type commands to control the computer. We can use it to move between folders, create files, and run code. The first command I ran was cd, which let me move into my project folder.

I changed the permissions of my private key (.pem) file by removing the default inherited permissions and granting read-only access to my user account. I also disabled permission inheritance to ensure that any future changes to the parent folder (such as the DevOps project folder) won’t affect the permissions of the .pem file.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-vscode_9328ada1)

---

## SSH connection to EC2 instance

To connect to my EC2 instance, I ran the following command in my WSL terminal: bash
ssh -i ~/.ssh/nextwork-keypair.pem ec2-user@<your-public-ip-address>
```
For example, in my case:
```bash
ssh -i ~/.ssh/nextwork-keypair.pem ec2-user@3.140.201.199
```
This command uses the private key (`.pem` file) I downloaded from AWS to securely authenticate and connect to the EC2 instance over SSH. Once connected, I could access the virtual server directly from my terminal.
---
If your instance is Ubuntu-based (instead of Amazon Linux), you’d replace `ec2-user` with `ubuntu`:

```bash
ssh -i ~/.ssh/nextwork-keypair.pem ubuntu@<your-public-ip>
```

### This command required an IPv4 address

A server’s IPv4 DNS address is the domain name system record that maps the server’s human-readable domain name (like example.com) to its IPv4 address. This allows computers and servers to locate and communicate with each other over the internet using easy-to-remember names instead of numerical IP addresses.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-vscode_e3069dca)

---

## Maven & Java

Apache Maven is a build automation and project management tool that helps developers build, test, and deploy Java projects. It also serves as a package manager — automatically downloading and managing the libraries and dependencies your project needs to run. Maven simplifies the build process and ensures consistency across development environments.

We are using Maven in this project because it automatically manages all the dependencies and libraries needed to build and run our Java web application. Maven simplifies the build process, ensures consistent project structure, and makes it easier to compile, test, and deploy the application efficiently.

Java is a popular programming language used to build different types of applications, from mobile apps to large enterprise systems.

ava is required in this project because it is the main programming language used to build and run the web application. It provides a stable, secure, and scalable environment for developing enterprise-level applications. Many of the tools we use, like Apache Maven and Amazon Corretto, are designed to work with Java, making it essential for compiling, testing, and deploying the project successfully.

---

## Create the Application

I generated a Java web app using the following command.
-DartifactId=nextwork-web-project names your project
-DarchetypeArtifactId=maven-archetype-webapp specifies that you're creating a web application.
-DinteractiveMode=false runs the command without pausing for user input, so Maven will go ahead and install everything without waiting for your confirmation.

I installed Remote - SSH to securely connect my VS Code editor to my EC2 instance. This allows me to directly access and work on my Java project files hosted on the server. With this extension, I can edit, run, and manage my code on the EC2 instance as if it were running locally.

Configuration details required to set up a remote connection include the Host name (a custom name for the connection), the HostName (the public DNS or IP address of the EC2 instance), the IdentityFile (path to the private key .pem file used for authentication), and the User (the username used to connect, such as ec2-user or ubuntu).

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-vscode_2939cf01)

---

## Create the Application

Using VS Code’s file explorer, I could see the project structure, including the src folder (which contains the source code). The src folder is further divided into webapp (for HTML, CSS, JavaScript, and JSP files) and resources (for configuration files). I also saw the pom.xml file, which is a Maven Project Object Model file that stores build and configuration details for the project.

Two of the project folders created by Maven are src and webapp, which organize the web application’s source code.
The src folder contains all the source files that define how the app works, and inside it, the webapp folder holds the web-related resources such as HTML, CSS, JavaScript, and JSP files that make up the user interface.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-vscode_45f91fd7)

---

## Using Remote - SSH

The index.jsp file is the main entry point or homepage of a Java web application. It’s a JSP (JavaServer Page) file that combines HTML and Java code to dynamically generate web content. When users visit the web app, the server loads and executes index.jsp first, displaying the initial page of the site.

I edited index.jsp by opening it in VS Code’s file explorer through the remote SSH connection to my EC2 instance. Inside the file, I modified the HTML content to customize the text displayed on the webpage — for example, changing the heading or message shown when the app runs.

![Image](http://learn.nextwork.org/confident_teal_noble_watermelon/uploads/aws-devops-vscode_7a1de541)

---

## Using nano

---

---
