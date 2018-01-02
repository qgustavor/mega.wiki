## Quick start:

```javascript
import { File } from 'megajs'

const file = File.fromURL('some file url')

file.loadAttributes((error, file) => {
  console.log(file.name) // file name
  console.log(file.size) // file size in bytes

  file.download((err, data) => {
    if (err) throw err
    console.log(data.toString()) // file contents
  })
})
```

*[Try the example above on CodePen](https://codepen.io/qgustavor/pen/YNPPqv?editors=0012)*

## API documentation:

* [MEGA](MEGA): the module entry point
* [Storage](Storage): creates a logged in connection instance to MEGA
* [File](File): allows access to *shared* files and folders
* [MutableFile](MutableFile): extends File allowing to change file metadata

## Other pages

* [Security model](Security-Model)
* [Code recipes and examples](Recipes)