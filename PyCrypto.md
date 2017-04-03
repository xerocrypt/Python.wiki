This is the Python Cryptography Toolkit.  The commonly-used crypto module for Python.


An operation to encrypt text can theoretically be simple, with certain text lengths and cipher modes. For example, to use DES in ECB mode to encrypt an eight character string:

`from Crypto.Cipher import DES`

`des = DES.new('01234567', DES.MODE_ECB)`

`plainText = 'abcdefgh'`

`cipherText = des.encrypt(plainText)`

`print(cipherText)`


In order to use a more secure cipher block chaining mode, we need to specify a random initial value (IV) and declare two instances of the cipher function since random values would be generated for both:

`from Crypto.Cipher import DES`

`from Crypto import Random`

`iv = Random.get_random_bytes(8)`

`desInstance1 = DES.new('01234567', DES.MODE_CFB, iv)`

`desInstance2 = DES.new('01234567', DES.MODE_CFB, iv)`

`text = 'abcdefghijklmnop'`

`cipher_text = desInstance1.encrypt(text)`

`print(cipher_text)`

`desInstance2.decrypt(cipher_text)`


## Using PyCrypto for Public Key Encryption
PyCrypto could also be used for public key cryptography operations. First, we could use it to generate a private key from which the public key could also be derived:

`from Crypto.PublicKey import RSA`

`from Crypto import Random`

`randomOut = Random.new().read`

`privateKey = RSA.generate(1024, randomOut)`

`print(privateKey)`

To encrypt data:

`publicKey = key.publickey()`

`cipherText = publicKey.encrypt('abcdefgh', 32)`

`print(cipherText)`

And to decrypt data:

`privateKey.decrypt(cipherText)`

[PyCrypto home...](https://www.dlitz.net/software/pycrypto/)
