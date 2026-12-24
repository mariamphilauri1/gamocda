PS C:\Users\4518\Desktop\gamocda> git init 
Initialized empty Git repository in C:/Users/4518/Desktop/gamocda/.git/
PS C:\Users\4518\Desktop\gamocda> git config --global user.name "Mariam Philauri"
PS C:\Users\4518\Desktop\gamocda> git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        index.html

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\4518\Desktop\gamocda> git add .
PS C:\Users\4518\Desktop\gamocda> git commit -m "added index.html"
[master (root-commit) d580606] added index.html
 Committer: Mariam Philauri <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 index.html
PS C:\Users\4518\Desktop\gamocda> git remote add orign https://github.com/mariamphilauri1/gamocda.git
PS C:\Users\4518\Desktop\gamocda> git status 
On branch master
nothing to commit, working tree clean
PS C:\Users\4518\Desktop\gamocda> git branch               
* master
PS C:\Users\4518\Desktop\gamocda> git push -u origin master
fatal: 'origin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
PS C:\Users\4518\Desktop\gamocda> git push -u origin master
fatal: 'origin' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
PS C:\Users\4518\Desktop\gamocda> git push -u  master      
fatal: 'master' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
PS C:\Users\4518\Desktop\gamocda> git push -u orign  master
info: please complete authentication in your browser...
PS C:\Users\4518\Desktop\gamocda> git push -u orign  master
info: please complete authentication in your browser...
PS C:\Users\4518\Desktop\gamocda> git push -u orign  master
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 218 bytes | 218.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/mariamphilauri1/gamocda.git
 * [new branch]      master -> master
branch 'master' set up to track 'orign/master'.
PS C:\Users\4518\Desktop\gamocda> git log
commit d5806063f37ee33c8797136c8960ef7246bbcf99 (HEAD -> master, orign/master)
Author: Mariam Philauri <@schools.emis.ge>
Date:   Thu Dec 24 11:30:04 2026 +0400

    added index.html
PS C:\Users\4518\Desktop\gamocda> git config --global user.name "Mariam Philauri"                    
PS C:\Users\4518\Desktop\gamocda> git status 
On branch master
Your branch is up to date with 'orign/master'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        README.md

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\4518\Desktop\gamocda> git add .
PS C:\Users\4518\Desktop\gamocda> git commit -m "added readmemd"
[master 4c0e387] added readmemd
 Committer: Mariam Philauri <@schools.emis.ge>
Your name and email address were configured automatically based
on your username and hostname. Please check that they are accurate.
You can suppress this message by setting them explicitly:

    git config --global user.name "Your Name"
    git config --global user.email you@example.com

After doing this, you may fix the identity used for this commit with:

    git commit --amend --reset-author

 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 README.md
PS C:\Users\4518\Desktop\gamocda> git push
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Delta compression using up to 20 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (2/2), 251 bytes | 251.00 KiB/s, done.
Total 2 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/mariamphilauri1/gamocda.git
   d580606..4c0e387  master -> master
PS C:\Users\4518\Desktop\gamocda> 