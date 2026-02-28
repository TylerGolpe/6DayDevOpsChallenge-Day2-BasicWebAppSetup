<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up a Web App in the Cloud

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-vscode)

**Author:** Tyler Golpe  
**Email:** tylerogolpe@gmail.com

---

## Set Up a Web App Using AWS and VS Code

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_7a1de541)

---

## Introducing Today's Project!

In this first day of the project, I'm establishing a development environment for a responsive web app using Maven/Java in an EC2 instance. I'm also generating an SSH key-pair (using ED25519 since it has compatability with the instance I'm generating) to use for both OpenSSH and the RemoteSSH extension in VSCode. Normally, the project requests you to make an IAM user, but I already have a Power user via the IAM Identity Center.

I'll probably do the next project today and not tomorrow, and tomorrow I'll probably do 2 days worth as well. I do enjoy working with AWS, so it's slowly becoming a hobby.

I mostly did this project just to keep myself moving on to the rest of the DevOps challenge. I haven't had much use of the "Code" suite available in AWS, so I'm just excited to get there and use it again. 

### Key tools and concepts

The primary AWS service used for this day was EC2. We mainly care about hosting and interacting with the development environment, so VSCode and the technologies of choice internally aren't as important for our use case.

### Project reflection

This project took me a bit under half an hour. It's very simple at nature: create a virtual machine, connect to it securely, set up a basic web app. Realistically, I probably could've finished it faster, but I wanted to ensure I was doing everything correctly.

I honestly expected everything in this project to flow as it did. I have enough experience with these utilities as-is, so I'm glad I didn't hit any strange roadblocks. 

---

## Launching an EC2 instance

### What I did in this step

This step is where we initialize our EC2 instance, generate our key pair, and launch a t2.micro instance on the Amazon Linux image. We're remaining in the free tier, and these options work just fine for our use case as well.

We first need to launch the EC2 instance so that we can actually have a development environment to build, test, and eventually deploy our web app from.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_7852fbf3)

### I also enabled SSH

SSH is a method of securely connecting to a destination host or server for programmatic access. SSH means Secure SHell, and it is essentially just that: a secure shell.

### Key pairs

A key pair is, as the name suggests, a pair of keys that are used to authenticate each other by allowing one-way encryption and decryption of text, also called assymetric encryption. If the private key encodes text, the public key can decode it. If they public key encodes text, the private key decodes it. This is used for securely authenticating who someone says they are, as public keys are usually available to decrypt something as a "verification" of the origin's identity.

### Downloaded key pair file

Once I set up my key pair, AWS automatically downloaded the .pem file, containing our private key. Only I have this private key, so only I can connect to the EC2 instance with it. This also means that I can distribute the same public key to multiple EC2 instances (think of elastic load balancing horizontally and spinning up extra instances) and use the single, same private key to connect to them all.

---

## Set up VS Code

### What I did in this step

In this step, we would configure VSCode as our primary IDE. VSCode is widely used, built on open-source foundations, and supports countless extensions for extra utility with multiple technologies, tools, and languages.

### What is VS Code?

VS Code is an IDE. IDEs are basically just fancy text editors for code with extra utilities and tools for debugging, formatting, and interpreting/compiling your code. 

I will be using VSCode for all of my remote management of the EC2 instance, as well as using the terminal in VSCode with AWS CLI to eventually programmatically access and manage things.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_53d05e68)

---

## My first terminal commands

The first command I ran in my terminal was to change my working directory. The command "cd" is quite literally "change directory" and that's what it's used for. 

### Updating file permissions

I changed the file permissions using the icacls utility in the basic command prompt on Win11. This can also be done with the GUI, but it's faster to just type the commands.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_9328ada1)

---

## SSH connection to EC2 instance

### What I did in this step

In this step, we're just connecting to our EC2 instance via SSH using our private key for authentication.

### Connecting to EC2

To connect to my EC2 instance, I used SSH, specified my private key, the user I'm attempting to connect as, and the destination (which was the IP in this case).
I forgot to take this screenshot originally, so the one I'm using is just a default.

### This command required an IPv4 address

A server's IPV4 DNS is the common, human-readable name (or supposed to be human readable) that maps out to the IP (or IPV4 specifically in this case). In this instance, the DNS name is basically just the IP with extra steps, so I kept the IPV4 IP instead. 

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_e3069dca)

---

## Maven & Java

### What I did in this step

In this step, we install Apache Maven and Amazon Corretto 8, a version of Java. These tools are for building Java web apps, so we're just confirming that there are no issues in the base installation.

### Why I'm using Maven

Apache Maven is a build tool for Java projects. It's open-source, used for automation and project management, and also is capable of other lanuages such as C#, Ruby, and Scala.

Maven is required in this project because we want to have as much build automation as possible. The goal is to provide developers with as much time to focus on the solution itself and not the implementation

### Why I'm using Java

Java is a programming language. It's quite old, quite supported, and very reliable. It also has a bunch of tweaks for memory utility via garbage collection, so it's remained popular.

Java is required in this project as the application we're developing is based on it. 

---

## Create the Application

### What I did in this step

In this step, we're running some Maven commands ti generate out Java web application.

### Creating the Java web app

I generated a Java web app using some Maven commands that specified the name, application type, and continues without prompting us for intervention (to say "yes" for certain installs).

### Installing Remote - SSH

We installed Remote SSH primarily for the convenience. We're able to use our familiar IDE but browse our destination's file system & still use the terminal as if we were SSH'd in normally.

### SSH configuration details

The configuration file specifies the name we want to list our destination as, the directory destination for our private key file, the user we're connecting as, and the actual destination address we're connecting to (which, in this case, is the IP of our EC2 instance).

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_2939cf01)

---

## Create the Application

### Exploring the project structure

Using VS Code's file explorer, we can see the entire file system of our EC2 instance, including hidden folders that aren't typically shown with just our "ls" command without flags.

Two of the project folders created by Maven are src and webapp, which contain the base folder that we're working in (src, and then main) and the files used primarily by our web application (webapp).

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_45f91fd7)

---

## Using Remote - SSH

### What I did in this step

In this step, we're going to configure our VSCode with the Remote SSH extension, edit our host configuration file for ease-of-use, and then connect.

### Updating the web app

The index.jsp is our base web application file. It hosts our HTML, but can also contain Java code. This allows our webpage to be dynamic and interactive. 

I edited index.jsp by simply opening the file in our IDE and editing the text. This simplicity is why we chose to use VSCode with the Remote SSH extension.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_7a1de541)

---

## Using nano

### Additional improvements

### Terminal vs IDE

To edit index.jsp, I used the nano utility as instructed. I typically prefer vim, but it's not as friendly for new users, so for this project, I chose to showcase nano.

Editing code in the terminal can feel a bit strange if you haven't used it before. It's a lot more difficult to precisely move around the file, as you can't "point and click" where you want to edit. However, the text editing power is all the same. If you don't have the ability to use an IDE, nano and vim are your best friends.

### Verifying my work

To verify my editing work in the terminal, I just checked the file again in the VSCode Remote SSH window. The file dynamically updated upon writing-out to the file, so it was a live check.

![Image](http://learn.nextwork.org/surprised_silver_peaceful_unicorn/uploads/aws-devops-vscode_a3324ad41)

---

---
