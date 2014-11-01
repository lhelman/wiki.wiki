# Shared git repository server with multiple users
We will create a group shared directory to share git repos with other users.

**The good**: With just one server, any distro, with ssh server, ideally with key only logins recommended) and proper firewall and the least amount of open ports, and no more resources than that, you will have a full private git repository to share with your friends.
**The bad**: This solution does not have any kind of locking or similar, so it should be used with care.


## Some configuration variables


    GITUSER=git
    GITGROUP=git
    GITDIR=/srv/git


## Create the git user and group (and directory)
    useradd --create-home --skel /dev/null --home-dir $GITDIR --shell /bin/false $GITUSER
    chgrp $GITGROUP $GITDIR
    chmod 2770 $GITDIR             # rwxrws---
## Make it group git for sharing
    setfacl -m d:g:$GITGROUP:rw $GITDIR
    mkdir $GITDIR/git-shell-commands
    setfacl --remove-all $GITDIR/git-shell-commands
    chmod g-sw $GITDIR/git-shell-commands
## Create the scripts for git-shell
    echo echo Available Commands: > $GITDIR/git-shell-commands/help
    echo 'echo "   ls - list all the repos"' >> $GITDIR/git-shell-commands/help
    echo 'echo "   create REPONAME"' >> $GITDIR/git-shell-commands/help
    echo 'echo' >> $GITDIR/git-shell-commands/help
    echo 'echo start with a git clone ssh://gitUSER@54it.com.ar:22122/srv/git/REPONAME' >>     $GITDIR/git-shell-commands/help
    echo 'echo to create a new repo: ssh to the remote server, create repo.git, and then git remote add origin ssh://gitUSER@example.com:PORT/srv/git/repo.git  and finally git push' >> $GITDIR/git-shell-commands/help
    echo 'echo' >> $GITDIR/git-shell-commands/help
    chmod 750 $GITDIR/git-shell-commands/help
    chgrp $GITGROUP $GITDIR/git-shell-commands/help

    echo "ls $GITDIR | grep -Fv git-shell-commands" > $GITDIR/git-shell-commands/ls
    chmod 750 $GITDIR/git-shell-commands/ls
    chgrp $GITGROUP $GITDIR/git-shell-commands/ls
    echo "reponame=\$(echo \$1 | sed -e 's|/||g' -e 's|\\.\\.||g' -e 's|\\(\\.git\\)*\$|.git|')" > $GITDIR/git-shell-commands/create
    echo "mkdir $GITDIR/\$reponame && cd $GITDIR/\$reponame && git init --bare" >> $GITDIR/git-shell-commands/create
    chmod 750 $GITDIR/git-shell-commands/create
    chgrp $GITGROUP $GITDIR/git-shell-commands/create

## Interacting with the git on the server
* On the server, create the needed users, give ssh access to them.
* On the client ssh to that server, and follow directions (ie: use the help command)


# Finally, from your desktop, to access the repo:
    git clone ssh://git@example.com/srv/git/mishinyrepo.git 


