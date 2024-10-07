## Running in DEV mode

Lisa Backup can be build in 'DEV' mode in order to use a different set of configuration files and settings. It allows working on the development of the application without messing with the production version of the application that may be present in the developer's environment. To build in DEV mode set the `RUN_MODE` cmake property to 'DEV'. 

You can find more information on DEV mode and implementation details [here]( https://github.com/otsakir/lisa-backup/issues/91).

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

## Versioning and packaging

The version of the application is currently set in packaging/lbackup/DEBIAN/control file. Use this command to see it:

    .../packaging $ grep Version  lbackup/DEBIAN/control | sed -e "s/Version:\s*//" -e "s/\s+//"
    0.1.0

### Debian

To create a debian package:

    .../packaging $ make debian

This will create an appropriately named .deb package like _lbackup_0.2.0-1_amd64.deb_ and place it in the 'packaging' directory.

### .tar.gz packages
Custom compressed binary packages with installation scripts are proposed instead of the debian for these early stages of development. To create such a binary:

    .../packaging $ make installer

Check for _lbackup.tar.gz_.









