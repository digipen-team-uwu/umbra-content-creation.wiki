If you are using [TortoiseGit](https://tortoisegit.org/), this is the page you are looking for.
> TortoiseGit is preinstalled in almost all DigiPen desktops.

## 1. Clone the repository
When you are at a git repository home page, click on **Clone and Download** and copy the url shown in the pop up window.
This step is the same for both [content creation](https://github.com/digipen-team-uwu/umbra-content-creation) and [assets](https://github.com/digipen-team-uwu/umbra-assets) repository.

![Find URL](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Clone_GetURL.jpg)

Go to the folder on your desktop where you want to put this repository in. Right click in the folder you will see a context menu with an option of **Git Clone...** as shown below. Click on that and a clone window will pop up.

![Clone Context](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Clone_OpenTortoiseGitClone.jpg)

Paste the URL you just copied from the website to the **URL:** field and click **OK**, the repository will be cloned.

![Clone Window](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Clone_Window.jpg)

> See? It's this simple to be a dev

## 2. Make you first commit
Just like SVN, you can commit and push in git to put your work on the cloud.  
Make some changes in the repository. I recommend try to put your name at the bottom of GitTest.txt file, if you've cloned it successfully you should see it at the root of this repository.

![Change File](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Commit_ChangeFile.jpg)

Right click in the folder and you should see **Git Commit->"master"** as an available option. Click it.

![Commit_Context](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Commit_Context.jpg)

Once you opened the commit window, select the files you want to add/delete/change to the repository, write a simple description for this commit, and click **Commit&Push**.  

![Commit_Window](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Commit_Window.jpg)

It might ask you for your login and password, put you github account and password here at this step.

## 3. Update the repository (Learn to Pull)
Just like SVN, you can update(Pull) from the repository to keep up to date with the others' work.
Right click in the repository folder to open the context menu, you should see an option called **Git Sync..**, click that

![Git_Sync](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Pull_Context.jpg)

There will be a window poping up. It might say nothing is changed, this is because your local repository have not talked to github since last time you push/pulled. Click on the **Pull** button to get the latest content! There might be merge conflicts and stuffs, if that happened, don't hesitate to grab a programmer.

![Pull](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Pull_Pull.jpg)

Now you are up to date!

## 4.Fetch(Optional) (I'm not pulling, just peeking)
What if you don't want to get the latest content immediately, just want to see what's up there online right now to decide whether the new change should put updated locally or not?

You might have noticed that In the **Git Sync..** window, next to the pull button there is a small arrow, click on that and you'll open up a drop down menu. Click **Fetch** and... Whoala! You can see all the remote changes without actually pulling them to your local repository!

![Fetch](https://github.com/digipen-team-uwu/umbra-content-creation/blob/master/wiki/TortoiseGit/Pull_Fetch.jpg)

Now you are all done with the most basic git repository setup. Migrate your work over and get started!