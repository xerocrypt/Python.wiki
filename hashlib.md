Used for hashing files or text input. The following algorithms are included by default:
* md5()
* sha1()
* sha224()
* sha256()
* sha384()
* sha512()

Example:

`hashlib.sha256(txtPassword).hexdigest()`


PyCrypto could also be used for hashing input. e.g.

`from Crypto.Hash import SHA256`

`SHA256.new('abc').hexdigest()`
