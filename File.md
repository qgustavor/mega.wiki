Allow accessing **shared** MEGA files and folders.

## Basic syntax:

```javascript
// CommonJS
const mega = require('megajs')
let file = mega.file(url)
let file = new mega.File(options)

// ES Modules
import { File } from 'megajs'
let file = File.fromURL(url)
let file = new File(options)
```

## Supported options:

If a string is passed it needs to be a shared MEGA url. It can be a `https://mega.co.nz` or a `https://mega.nz` file. The new URL format with `/file/` or `/folder/` is also supported.

If an object is passed it needs to have the options below:

* `downloadId`: `https://mega.nz/#!THIS_PART!...` of the share link; a string
* `key`: `https://mega.nz/#!...!THIS_PART` of the share link; string or a Buffer; optional
* `directory`: `true` if loading a shared folder

## Properties:

* `name` - File name✝
* `attributes` - Object of attributes✝
* `size` - File size
* `key` - File key(buffer)✝
* `timestamp` - File creation time (unix timestamp in seconds)
* `nodeId` - File ID
* `downloadId` - Link ID to file. Only if created from link.
* `directory` - Boolean if file is directory.
* `children` - Array of files for directories.

✝ Those values are null or undefined when an encryption key isn't specified. See [security model](security-model) for more information.

## Methods:

### `.loadAttributes(callback)`

Load and decrypt file attributes. Attributes normally contain file name (`'n'`) but is possible to put anything there, as long it can be encoded as JSON. Isn't needed for files loaded from logged sessions. Trying to call it in a [`MutableFile`](mutable-file) will throw an error.

```javascript
mega.file(...).loadAttributes((err, file) => {
  // now file properties were loaded
})
```

This function can be also be used to load file information contained in shared folders.

### `.download([options], [callback])`

Download and decrypt file contents into a readable stream or, if a callback is specified, into a buffer.

```javascript
file.download().pipe(fs.createWriteStream('myfile.txt'))

file.download((err, data) => {
  // data is buffer
})
```

This function downloads files using chunked multiple parallel connections to speed up downloading. Similar to the MEGA implementation it first loads a 128KB chunk, then a 256KB, increasing it until it reaches 1MB. You can use the options below to control that.

* `maxConnections`: the number of parallel connections is defined (default: 4);
* `initialChunkSize`: first chunk size, in bytes (default: 128KB);
* `chunkSizeIncrement`: how many bytes to increment each time (default: 128KB);
* `maxChunkSize`: maximum chunk size, in bytes (max 1MB);
* `returnCiphertext`: if `true` the ciphertext will be returned, which can be decrypted later using [`decrypt`](https://github.com/qgustavor/mega/wiki/MEGA#encryptkey--decryptkey) function.

The download function also support `start` and `end` options, like [`fs.createReadStream`](https://nodejs.org/api/fs.html#fs_fs_createreadstream_path_options).

## Examples:

An example of loading a file by the share URL and downloading it can be seen on [Quick Start](https://github.com/qgustavor/mega/wiki#quick-start).

Loading a shared folder structure using `.loadAttributes`:

```javascript
const folder = mega.file('https://mega.nz/#F!05tCjaAL!vvW0A_hWjGTnKdG0pGNanw')

folder.loadAttributes((err, folder) => {
  if (err) throw err
  console.log(folder.name) // 'Test Folder'

  // Get the first file in the folder
  const file = folder.children[0]
  console.log(file.name) // "hello-world.txt"
  console.log(file.size) // 12 (bytes)

  // Files can be used as normal shared files, for example:
  file.download((err, data) => {
    if (err) throw err
    console.log(data.toString()) // "Hello World!"
  })
})
```

*[Try the example above on CodePen](https://codepen.io/qgustavor/pen/XpJJRR?editors=0012)*