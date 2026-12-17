Version Control Simulation Reflection



Branching and Managing Changes

To complete this simulation, I cloned my empty GitHub repository locally and worked in separate feature branches rather than committing directly to main. I began by creating the feature/header branch with git checkout -b feature/header, created index.html with a basic HTML structure and header section, and staged and committed those changes. Next, I created a second branch, feature/footer, to add a footer element independently. Working across isolated branches kept each feature organized and made it easy to track progress. One challenge I encountered early on was that my local repository did not have a main branch yet because the GitHub repo started empty. Running git branch helped me diagnose the issue, and I created main with git checkout -b main before pushing with git push -u origin main.



Handling the Merge Conflict

To simulate a real-world conflict, I edited the footer section of index.html on both feature/footer and feature/header. After merging one branch into main, merging the other introduced overlapping changes that required conflict resolution. Running git status was especially helpful for confirming whether my working tree was clean or still had uncommitted edits. I also learned the importance of saving files in VS Code before running Git commands, as well as checking typos in commands like git push origin main before pushing updates to GitHub.



Pull Requests and Code Quality

Finally, I pushed main to GitHub and opened a pull request comparing main against a review/main branch. At first, GitHub reported no differences because both branches pointed to the same commit, so adding a review comment commit on main allowed me to generate a clear diff and write a summary of my changes. This step showed how pull requests act as a vital quality-control checkpoint—allowing peers to inspect exact line changes, leave constructive feedback, and approve work before it enters the main codebase.

