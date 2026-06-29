It means encrypting the data. while transferring data from client & server. It converts plain text into cipher text. so this the encryption
Encryption types:
1. Symmetric Key encryption.
2. Asymmetric key encryption.

SYMMETRIC KEY ENCRYPTION: It's using a single key to encryption data and also for decryption the same data. comparatively symmetric is the faster but not safe. any one can get the encryption key for the datas.
In the symmetric key encryption it's uses the ALGORITHM to create the encryption key.
ALGROTHIM:
symmetric uses the AES (advanced encryption standard) and DES (data encryption standards).

ASYMMETRIC KEY ENCRYPTION: This encryption are using two pair of keys to encrypts the data.
1. public key
2.private key
public key :this key is used to encrypts the data.
private key: this key is used to decrypts the encrypte the data.
comparetively Asymmetric key is most secure.
ALGORTHIM: it's uses RSA ( rivest-shamir adleman). 


AES method command tho encrypt the data. by using the openssl to encrypt the data.
**openssl enc-aes-256-cbc -salt -pbkdf2 -in plaintext.txt -out secert.enc (this command used to encryption key the data)**
**openssl enc-aes-256-cbc -d -salt -pbkdf2 -in secert.enc -out decrypted.txt ( this command used to decrytpion key the data)**
-d---> this flag specifies that the operation is deceryption.
-aes-256-cbc---> uses the AES algorithm with the 256bits key in cipher block chaning mode.
-salt --->  indicate that a random salt was used during encryption ( the default). this salt is read from the 16 bytes of the secert.enc file, which start with the ASECII string "salted" followed by the 8-bytes salt value.
-pbkdf2 --> to generate the encryption key and initialization vector(iv) from your password . this more secure than older methods.


ASYMMETRIC ENCRYPTION KEY BY USING RSA ALGORITHM:
generate RSA keys:
**openssl genrsa -out private.pem 2048 --> private key**
**openssl rsa -pubout -in private.pem -out public.pem -->public key**
encrypt a message with a public key:
**openssl pkeyutl -encrypt -pubin -inkey public.pem -in message.txt -out encrypted.msg **
Decrypting a message with private key:
**openssl pkeyutl -decrypt -inkey private.pem -in encrypted.msg -out new.txt **

