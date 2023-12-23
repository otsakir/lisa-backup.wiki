## Settings

### initialized
    true/false

### taskrunner/mode
    1 - GUI
    2 - Scripts

### taskrunner/ShowConfirmation
    2 - show a message box when a task is triggered

### logging/loglevel
    1 - All
    2 - Errors

### ApplicationFilePath
TBD

### triggersAsUuids
 
Map of [taskname, triggering-uuid]

#### debug print

QMap(("asdf", QVariant(QString, "7e28f3bc-e41a-401f-b17f-c1bf19d47b45"))("ffff", QVariant(QString, "7e28f3bc-e41a-401f-b17f-c1bf19d47b45"))("ffffff", QVariant(QString, "7e28f3bc-e41a-401f-b17f-c1bf19d47b45")))

 

## Task file

Task files are created under ~/.lbackup and are named as *.task. They are serialized using _QDataStream_ and have the following data structure:

| Field name           | Type | Description |
| -------------------- | -----| -------------------------------------------- |
| magic number (header) | uint 32 | use value 0x6C697361 - i.e. l-i-s-a |
| Task file version (header) | int32 | task file version | 
| QDataStream qversion (header) | uint 32 | version of Qt data serialization protocol |
| backupDetails | BackupDetais | generic task info like name, systemd fields and destination path|
| vector of source detail entries |QVector of SourceDetails| each entry describes a source to backup files from |


#### Rational

For proper implementation of versioning in files in Qt see [this](https://doc.qt.io/qt-5/qdatastream.html]). This is not a proper implementation. It does store an integer value for versioning and maps that to a specific QT DataStream version though.


