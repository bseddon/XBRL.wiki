The XBRLQuery core supports the ability to sign and later verify a compiled taxonomy document.  This allows you to distribute a taxonomy while allowing a recipient to verify the taxonomy is unchanged and created by you not someone else.

##Public/Private key pair

A taxonomy could be hashed using a hash algorithm like SHA256 and the hash made available.  A user will then be able to hash the taxonomy and find out if their hash is the same as the existing hash.  But with such a simple mechanism there is nothing to prevent a user changing the taxonomy and generating a new hash.  

Much better is to use a private/public key so the file
The first thing to is generate a key pair.  There are many ways to do this.  One is to [use an on-line service](http://travistidwell.com/jsencrypt/demo/) that will provide the two components you can save into a file.  Another is to generate a certificate and export the private key.  The certificate will act as the public key.
