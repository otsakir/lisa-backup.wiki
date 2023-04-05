## Directories

The following directories are used

### ~/.lbackup

Holds backup .task files.

### ~/.lbackup/scripts 

For each task, a bash script file is generated and kept here

### ~/opt/lbackup

In debug mode, this is the directory for application utility scripts like `install-systemd-hook.sh` and `bundle-git-repo.sh`. There is also the `template` subdir that holds parametric template files to create the backup scripts and the system services. This directory is used when having built with QT_DEBUG.


## Manual setup

Assuming there is a proper binary at hand, make sure `/opt/lbackup` looks like this:

```
/opt/lbackup$ tree
.
├── bundle-git-repo.sh
├── install-systemd-hook.sh
└── template
    ├── backup.sh.tmpl
    └── lisa-backup.service

1 directory, 4 files
```








