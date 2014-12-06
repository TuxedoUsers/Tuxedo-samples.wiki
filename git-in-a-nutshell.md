# How to use git
So if you've downloaded VirtualBox VM Tuxedo Samples v2, it already has git and associated tools installed.  Login to tuxtest and open up a terminal window.  From there you can simply use this command:

    git clone https://github.com/Tuxedo-Samples/Tuxedo-samples.git

This will clone the Tuxedo-samples repository into a directory called Tuxedo-samples.  At that point you can edit files, add files, etc.  When you are ready to update the github repository, you would then issue:

    git add <file> <file>...

Which will add the files you've changed or create to the git index (list of files you want to commit).  Then do a commit to commit the changes in the local (cloned) repository.

    git commit

This will either bring you into vim to edit the commit comment, or tell you that you have changed files or added files that you still need to add.  If needed, add those files and then try the commit again.  Once the changes have been committed to your local repository, you then use the push command to push the changes to github with:

    git push https://github.com/Tuxedo-Samples/Tuxedo-samples.git

which will ask you for your github username and password.  Once that's complete, you're done.

