## Quick start:

```javascript
import { File } from 'megajs'

const file = File.fromURL('https://mega.nz/#!N90lwbqL!MkbqwNRYPF4uFCN35zetE3PHOzP-NQc20hasZxPg5k8')

file.loadAttributes((error, file) => {
  console.log(file.name) // 'test.txt'
  console.log(file.size) // 85 (bytes)

  file.download((err, data) => {
    if (err) throw err
    console.log(data.toString()) // "MEGA", in ASCII art
  })
})
```

*[Try the example above on CodePen](https://codepen.io/qgustavor/pen/YNPPqv?editors=0012)*

## API documentation:

* [MEGA](MEGA): the module entry point
* [Storage](Storage): creates a logged in connection instance to MEGA
* [File](File): allows access to *shared* files and folders
* [MutableFile](MutableFile): extends File allowing to change file metadata

## Implementation notes:

* [Security model](Security-Model)