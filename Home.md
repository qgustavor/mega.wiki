## Quick start:

```javascript
import {createWriteStream} from 'fs'
import {File} from 'mega'

const file = File.fromURL('https://mega.nz/#!MAsFwa4b!d8o1uz6SffMAATSQmERLIYITkyc-eTbKQ6xqI3IQSms')

file.loadAttributes((error, file) => {
  console.log(file.name) // big-buck-bunny_trailer.webm
  console.log(file.size) // 2.1MB (in bytes)

  file.download().pipe(createWriteStream(file.name))
})
```

## API documentation:

* [mega](https://github.com/qgustavor/mega/wiki/mega): the module entry point
* [Storage](https://github.com/qgustavor/mega/wiki/storage): creates a logged in connection instance to MEGA
* [File](https://github.com/qgustavor/mega/wiki/file): allows access to *shared* files and folders
* [MutableFile](https://github.com/qgustavor/mega/wiki/mutablefile): extends File allowing to change file metadata

## Implementation notes:

* [Security model](https://github.com/qgustavor/mega/wiki/security-model)