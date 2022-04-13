Welcome to the Cognixia wiki!

# 1. Creating a Github Issue for Devops Learning update the learning in your text file and keep updating the progress

* Go to the issues tab on GitHub
* If you haven't created a new issue then create a new issue 
* Give the new issue a title and then list all the activities that we covered in class
* Then submit a new issue

# 2. Creating a private repo and establish the connection to work with private repo

* Create a new repository and make it private
* Use ssh-keygen -t rsa to generate a public and private key
* Use cat (pathname of where the public key is) to show the public ssh key
* Go to GitHub settings and navigate to the SSH and GPG key and copy and paste the ssh key
* Go to the GitHub home and use the SSH URL
* Use the command git clone (SSH URL)
* Say yes to trusting GitHub
* Give the password if asked
* Use the command ssh -T gig@github.com to confirm user authentication

# 3. Forking; Fork my Repo Make the Changes and Create a Pull Request

* Go to a public repository and press fork on the top right
* Create a name for the forked repository
* Then go pull request tab and make a pull request for certain files or the entire repository

# 4. Setup Upstream Branches

* Create a local branch by using git branch (name of the file) that matches a repository that you have or that you want to create one
* Use git push -u origin (name of git branch)
* You can check if the repositories are the same through git switch (name of the branch)
* You can also delete the branch from the remote repository by using git push origin --delete (name of branch)

# 5. Demonstrating Git Fetch and Git Pull
* Make a local directory
* Clone the remote repository
* After the connection is established and there are changes on the remote repository that are not on the local machine, you need to either pull or fetch them
* You can use the command git fetch to retrieve the updated files from the repository
* You can also use the command git pull to retrieve the changes made in the repository

# 6. Topics about Jenkins
* Installing Jenkins and configuring Jenkins
* Creating a job
* Configuring a job
* Building a job
* Built in node
* Locating the workspace on the local machine
* Periodically build
* Linking to a Github repository
* Looking at console outputs
* Github Webhooks
* Jenkin plugins
* Upstream and downstream
* Matrix based security
* Project matrix security
* Project based security
* User permissions
* Adding or deleting a user