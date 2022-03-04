Clone a wiki

https://gist.github.com/subfuzion/0d3f19c4f780a7d75ba2<br>
Any GitHub wiki can be cloned by appending wiki.git to the repo url, so the clone url for the repo https://myorg/myrepo/ is: git@github.com:myorg/myrepo.wiki.git (for ssh) or https://github.com/my/myrepo.wiki.git (for https).

Download the E-book from the left side of the page:

https://git-scm.com/book/en/v2

A google slides power point:

https://docs.google.com/presentation/d/1lr-HGI_YGprGQ5FHvaaTrN5oMY-Sfq4yWpWTOq1WSO4/edit#slide=id.p

An interesting youtube tutorial. Explains basic concepts extremely well:

https://www.youtube.com/watch?v=BCQHnlnPusY

Initalizing a new repo on your own PC and pushing to Github

https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/

Generating SSH - Keys

https://help.github.com/articles/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent/

Google: Jenkins, the Definitive Guide PDF

Github Commands: 

    git config --global user.name "username"
    git config --global user.email email@email.com
    git config --list

    git init               //Create a directory, cd into the directory and run this command
    rm -rf .git            //Revereses the git init command
    git clone "web_link.git"
    git clone <url> --branch <branch> --single-branch <folder>      //Clone a single branch
    
    git log <optional>     //You can use -2 at optional to show the last two commits
    git remote
    git remote -v
    git remote add origin git@github.com:dylanchristopherson/Arduino_code.git    //An example
    git remote rm origin   //Removes a remote
    git status

    git mv README.md README      //Renames a file
    git branch <branchName>      //Creates a new branch
    git checkout <branchName>    //Switches to branch
    git checkout -b <branchName> //Create and checkout new branch
    git branch -d <branchName>   //Deletes branch

    git merge <branchName>       //Make sure you checkout master first so you merge <branchName> into master
                                 //After git merge, conflicts may pop up
    git status
    
    git branch                   //Tells you working branch
    git branch -v
    git branch --merged          //OR --no-merged

    git add .                    //Adds all files for staging     
    git commit -a -m "Message"
    git push origin master
    git push origin HEAD         //HEAD refers to the top of the current branch (The branch you're using)

    git pull origin master       //Pulls updates from github
                                 //OR
    git fetch master
    git merge master             //First fetch and then merge from github

    git remote add origin "web_link.git"