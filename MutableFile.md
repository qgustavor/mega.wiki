Extends [`File`](File) adding methods that are only available when logged in.

**Please note:** what are mutable are the attributes of the files and folders, **not** their contents, as this library don't support this and, at the time of writing, MEGA don't support it.

## Basic syntax:

Those objects can be only accessed when logged in and can only be accessed via the properties of the [`Storage`](Storage) object.

```javascript
storage.root.children[0] // the first file in the root of the storage
```

## Methods:

### `.upload(options | name, [data], [callback])`

```javascript
fs.createReadStream('myfile.txt').pipe(folder.upload('myfile.txt'))

folder.upload('myfile.txt', 'Hello world!', (error, uploadedFile) => {})
```

Upload a file to a folder.

To input data you can input a buffer, string or stream in the data argument or, as it returns a [stream](https://nodejs.org/api/stream.html), pipe data into it. To handle upload completion or errors you can either use the callback, which will return either an error as its first argument or the uploaded file instance as its second, or, if you don't specify a callback, listen for `complete` and `error` events.

**Supported options:**

* `name`: file name, *required*
* `attributes`: object of file attributes
* `key`: encryption key, Buffer or string; 192 bit; because MAC verification part of it be different in final key
* `size`: file size. **This is important:** MEGA's API needs final data length before uploading can start, streaming only fully works if you specify the size of your data. Otherwise it needs to first buffer your data to determine the size. Set this variable **always** where possible!
* `thumbnailImage`: the Buffer or Stream of the thumbnail image
* `previewImage`: the Buffer or Stream of the preview image
* `maxConnections`: the number of parallel connections is defined (default: 4);
* `initialChunkSize`: first chunk size, in bytes (default: 128KB);
* `chunkSizeIncrement`: how many bytes to increment each time (default: 128KB);
* `maxChunkSize`: maximum chunk size, in bytes (max 1MB);

Thumbnail images are 120px x 120px JPEG images with 70% quality. Preview images are JPEG images with a maximum width and height size of 1000px and 75% quality. Please use those settings to avoid breaking compatibility with other MEGA clients. This library don't generates neither preview or thumbnail images, only provides a way to uploading those.

Uploading data without encryption is supported and [is documented here](../Recipes#uploading-without-encryption).

The upload stream is always returned even when a callback is specified. Standard events for [Writable
 Streams](https://nodejs.org/api/stream.html#stream_class_stream_writable), like `error` and `finish`, and methods, like `.pipe()` and `.write()`, work normally.

### `.mkdir(options | name, callback)`

```javascript
folder.mkdir('dirname', (err, file) => { ... })
```

Create a new folder inside the current folder.

**Supported options:**

* `name`: directory name, *required*
* `attributes`: object of file attributes
* `key`: encryption key, Buffer or string; 128 bit; only used internally (when sharing folders other key is used)

### `.importFile(File | URL, callback)`

Import a file to the specified folder. It accepts File objects (from `new File`) or URLs of shared files.

```javascript
folder.importFile('https://mega.nz/#!...', (err, file) => {
  // `file` is a instance of MutableFile
})
```

### `.link([options], callback)` / `.shareFolder([options], callback)`

Make download link for a file or folder. `.shareFolder` only works for folders, `.link` works for both (but calls `.shareFolder` internally).

```javascript
file.link((err, url) => {
  // url: https://mega.nz/#!downloadId!key
})
```

Supported options:

* `noKey`: set `true` to return a url without an encryption key
* `key`: only works for folders, encryption key, can be a string or buffer, 128 bit

### `.delete(permanent, callback)`

Delete file, permanently if `permanent` is true, otherwise file is moved to rubbish bin.

```javascript
file.delete((err) => {
  // file was moved to rubbish bin
})
```

### `.moveTo(target, callback)`

Move a file to target, which can be a folder object or it's nodeId.

```javascript
file.moveTo(storage.root, (err) => {
  // file was moved to storage root
})
```

### `.setAttributes(attributes, callback)`

Set the the attributes of a object. Doesn't remove the current ones, but can overwrite those.

```javascript
file.setAttributes({someAttribute: someValue}, (err) => {
  // attribute was set
})
```

### `.uploadAttribute(type, [buffer|stream], [callback])`

Upload a thumbnail or preview image to the existent file. Fails if the node is a folder.

The argument `type` can be a string (`thumbnail` or `preview`) or a integer (`0` and `1`).

### `.rename(newFileName, callback)`

Rename a file.

```javascript
file.rename('hello-world.txt', (err) => {
  // file was renamed
})
```

### `.setLabel(label, callback)`

Set file's label, where `label` can be a number between 0 and 7 or a valid label color the following: 'red', 'orange', 'yellow', 'green', 'blue', 'purple' and 'grey'.

```javascript
file.setLabel('red', (err) => {
  // file label is red now
})
```

### `.setFavorite(isFavorite, callback)`

Set file as favorite is `isFavorite` is `true`

```javascript
file.setFavorite(true, (err) => {
  // file is now a favorite
})
```

## Events:

Same events as for Storage objects. Only trigger for a specific file.

* `move` - File was moved to another dir. Parameters: olddir.
* `delete` - File was deleted.
* `update` - File metadata was changed.
