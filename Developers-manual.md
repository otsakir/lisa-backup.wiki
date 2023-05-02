## Directories

The following directories are used

### ~/.lbackup

Holds backup .task files.

### ~/.lbackup/scripts 

For each task, a bash script file is generated and kept here

### /opt/lbackup

In debug mode (built with QT_DEBUG), make sure this directory is in place. It's where application utility scripts like `install-systemd-hook.sh` and `bundle-git-repo.sh` are looked for. There is also the `template` subdir that holds parametric template files to create the backup scripts and the system services.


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

## Helper scripts

`install-systemd-hook.sh`

To remove a systemd service handler named lbackup-**test**.service (under /etc/systemd/system)

    $ /opt/lbackup/install-systemd-hook.sh remove -s test








