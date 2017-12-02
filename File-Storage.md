### Parameters location
Parameters are stored in the `.\Logger.Config.ini`

### Supported parameters
* `MaxFileSize` - Maximum file size. (By Default = 0 -  Ultimate file size)
* `FilesCount` - Maximum number of files. (By Default = 1 - Write all data into one file)
* `DateTimeFormat` - Date time format in log file (By Default = `YYYY.MM.DD HH:NN:SS:ZZZ`)
* `LogFilePath` - Log file location. (By Default = Executable file folder with the name <App name>.log)

### How to use
```ini
[TFileStorageSettings]
MaxFileSize=1024
FilesCount=5
```
**Result**:

5 files with a maximum size of 1Kb will be created:
```
<AppName> #001.log
...
<AppName> #005.log
```