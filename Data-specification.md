## Task file

Task files are created under ~/.lbackup and are named as *.task. They are serialized using _QDataStream_ and have the following data structure:

| Field name           | Type | Description |
| -------------------- | -----| -------------------------------------------- |
| systemdId    | QString | identifier part for the systemd service name |
| friendlyName | QString | user friendly name of the task               |
| systemdMountUnit | QString |e.g.  media-username-label |
| destinationBasePath | QString | root directory of the inserted medium when mounted |
| destinationBaseSuffixPath | QString |together with 'destinationBasePath' forms the destination directory for the backup |
| omtEnabled | bool | on-mount-triggering enabled |


