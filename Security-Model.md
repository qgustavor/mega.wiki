## Logged sessions are unsafe when used in web pages

The Web Platform security model is something like "always trust on the server". That's because most of developers which write standards had problems with pages cached for a long time causing problems. So if a server can be trusted (i.e. TLS certificates are OK) it will have higher priority than local stored data.

So a website is only safe as if the server serving it isn't compromised. Doesn't matter if you use HTTPS or do client side checksums checks (like MEGA do, those are just [security theater](https://en.wikipedia.org/wiki/Security_theater)) because if some of the checked resources can be tampered nothing stops the verification script also being tampered. Even long caching the verification script, enforcing it with service workers or anything similar will not work, because the server will have the priority.

TL;DR: don't use [`Storage`](Storage) in a web page.

## Encryption keys are optional in some cases

MEGA allows access to some file and folder metadata without needing encryption keys. Because this detail this library don't requires specifying encryption keys.

If your use case needs access to decrypted data assert the existence of `file.key`. Not all use cases need it, like checking if a folder exists or if folder contents were modified. Working example: the folder2rss tool, in order to provide users more privacy, works [with keys](https://tinyurl.com/folder2rss?81skTRYK!Ybk7gc4oQfbOM_5P3POzcw) and [without encryption keys](https://tinyurl.com/folder2rss?81skTRYK).

## Just some data is encrypted

MEGA only encrypts the following data:

* File contents
* File names
* Thumbnails and preview images
* Encryption keys
* Color labels and favorite state
* Video metadata

The following data are not encrypted:

* File sizes, upload dates, IPs, user agents
  (is hard to avoid this data being collected)
* Folder structure
* Sharing info
* If a file was or not a thumbnail or preview image

## This library allows non-random keys

Because it makes testing easier and allows password-based keys but when security and privacy is needed don't use any type of passwords directly as keys, instead consider using [key derivation functions](https://en.wikipedia.org/wiki/Key_derivation_function). [Safe MEGA](https://qgustavor.github.io/safe-mega/), as an example, uses 256000 iterations of PBKDF2-SHA512, using the SHA512 of the folder handler and/or a URL specified string as salt.

## MEGA cryptography isn't that great...

It don't uses salts or IVs on most situations. In general there isn't any problem because keys are generated randomly and usually used only once. Exceptions: attributes, thumbnail/preview images and files, which all of those use the same key.

Not all data is authenticated: thumbnails and preview images are encrypted and decrypted without any authentication. Files are authenticated via MAC then Encrypt, [which isn't good](http://crypto.stackexchange.com/a/205). The MAC algorithm used allows IVs, but is uncommon: it consists of repeatedly XORing the plaintext with the IV, then encrypting the result with the file key (using AES-ECB). Attributes are worse: the only check is if the decrypted data starts with `MEGA{"` allowing data to be changed by the server as long the client allow part of data being corrupted (which, in case the corrupted block happens to be inside a string, because `JSON.parse` it just have a 10.2% chance of happening).

[Some people find 128 bit keys are too low](https://twitter.com/sc00bzt/status/293128359809011713), even if [it's unbreakable](https://crypto.stackexchange.com/a/3623).

## This library allows skipping MEGA's default encryption scheme

You can skip MEGA's crypto and use other crypto. Do you like GPG crypto? Use it. Prefer ChaCha20-Poly1305? Go ahead with it! You can even upload and download non-encrypted data if you want. You want to do funny things? [Why not?](https://mega.nz/#F!g4FlSYTZ!EspirituosaPIRANGUEIRA "Don't got it? Disable encryption.")