# What's an SSL certificate?
A Secure Socket Layer (SSL) certificate is a security protocol which secures data between two computers by using encryption. In simple words - an SSL certificate is a data file that digitally ties a Cryptographic Key to a server or domain and an organization’s name and location.
When or where to use?
Whenever you want to encrypt the transmitting data between two computers. Normal web traffic is sent unencrypted over the Internet. That is, anyone with access to the right tools can snoop all of that traffic. Obviously, this can lead to problems, especially where security and privacy is necessary, such as in credit card data and bank transactions. The Secure Socket Layer is used to encrypt the data stream between the web server and the web client (the browser).
EX.
* When transmitting your username or password
* Personal information such as Address, SSN, Mobile No. 
* Credit card detail
* or other info while doing online payments
* and many other...
# What’s the Difference Between TLS and SSL?
None. TLS is one of the version of SSL. [search which version yourself]
# Still, Why should I use it?
If SSL utilizes public key cryptography to encrypt the data stream traveling over the Internet, why is a certificate necessary? The technical answer to that question is that a certificate is not really necessary - the data is secure and cannot easily be decrypted by a third party. However, certificates do serve a crucial role in the communication process. The certificate, signed by a trusted Certificate Authority (CA), ensures that the certificate holder is really who he claims to be. Without a trusted signed certificate, your data may be encrypted, however, the party you are communicating with may not be whom you think. Without certificates, impersonation attacks would be much more common.
 So use it
* to increase customers trust on your website
* improve google ranking, SEO
* Google identifies sites without SSL and mark them unsafe( and surely you don't want that)
# Certificate type?
1. **Single domain** E.g. sahilsabbag.com
2. **Multi domain** E.g. help.sahilsabbag.com, blog.sahilsabbag.com
3. **Wildcard** E.g. *.sahilsabbag.com
# SSL Certificate Validation Levels?
CAs have diversified certificate validation levels in response to a growing demand for certificates. Some organizations use SSL just for encryption, while others want to show their customers that they are a trusted company. Different needs have resulted in different certificate validation levels.
> **Domain Validation (DV SSL)**
> This type of SSL certificate is ideal for securing blogs, social media apps, and personal websites. The certificate authority does not guarantee for  an organization’s identity, and only domain ownership is verified.

> **Extended Validation (EV SSL)**
> The certificate authority verifies domain ownership and conducts a thorough investigation of the organization associated with the EV certificate. Strict rules are followed when reviewing an extended validation request, and the CA has to verify the following: 
> 1. The identity of the organization matches official records.
> 1. The physical, legal and operation existence of the entity.
> 1. The organization has exclusive rights to use the domain specified in the SSL certificate.
> 1. The organization has appropriately authorized the issuance of the EV SSL certificate.

# What’s a Certificate Signing Request (CSR)?
 (CSR) is an encrypted block of text that includes your organization’s information, such as country, email address, fully qualified domain name, etc. It is sent to the Certificate Authority when applying for an SSL certificate.
# How to get an SSL certificate?
Certificates are verified and issued by Certificate Authority (CA) trusted by client. 
SSL makes use of what is known as asymmetric cryptography, commonly referred to as public key cryptography (PKI). With public key cryptography, two keys are created, one public, one private. Anything encrypted with either key can only be decrypted with its corresponding key. Thus if a message or data stream were encrypted with the server's private key, it can be decrypted only using its corresponding public key, ensuring that the data only could have come from the server.
1. Generate CSR(contains info about your organization which will be verified by CA) and a key pair(i.e. public and private key) on your server.
1. Send CSR and your public key to CA.
1. CA will verify your legal identity, whether you own the mentioned domain submitted in your application, etc. etc.
1. After verification, your organization will receive an SSL certificate including business details and public key.
1. Go ahead and install this certificate on your server.
1. When a CA issues the certificate, it binds to a certificate authority’s “trusted root” certificate. Root certificates are embedded into each browser and connected to individually issued certificates to establish an HTTPS connection.

# Self-Signed Certificate
 Self Sign Certificate means the certificate is signed by the same individual whose identity it certifies. Here, in signing procedure the private key is signed by the owner of the certificate itself (not by trusted Certificate Authority). Self-sign certificate comes up with free of cost which encourages internet users to secure website with free SSL Certificate.
# Let's create some certificates
To create our own certificate, we are going to use a tool named openssl. As described in above steps, first you should have a public-private-key-pair and a CSR. Then you will send your CSR along with your public key to a CA which will sign your CSR and makes you certified.
So for this tutorial, we are going to create our own CA which will in turn will be used to create certificate for other CSR. Of-course our CA would be self signed. 
> Creating self signed certificate
> 1. Create public-private key-pair: First we are going to create an encrypted(using des3 algorithm) key-pair, protected with some password using some algorithm(I'm going to use most commonly used algorithm - RSA)

>      1.a) openssl genrsa -des3 -out key_pair.key 2048    (will prompt for password)

>      OR

>      1.a) openssl genrsa -des3 -passout pass:xyz -out key_pair.key 2048    (will encrypt with password xyz)

>      OR

>      1.a) openssl genrsa -des3 -passout file:passFile.txt -out key_pair.key 2048    (will encrypt with password provided in file 'passFile.txt')

>      OR

>      you can choose not to encrypt key-pair with command
>      1.a) openssl genrsa -out key_pair.key 2048    also if later you realize that you want to encrypt this key pair you can do so by running command
>       openssl rsa -in key_pair.key -des3 -out key_pair.key      (again, it will prompt you for a password)



***

       _If you want to export your public key from key pair and use this command_
        openssl rsa -in key_pair.key -pubout -out public.key    _(-pubout option exports public key)_

***

>     Each time you use encrypted key_pair.key, it will require a password. We can remove passphrase with below command
>     1.b) openssl rsa -passin file:passFile.txt -in key_pair.key -out selfSignedCA.key  (using passFile.txt it will remove passphrase and create a    >     key file selfSignedCA.key, you can remove key_pair.key if you want)
>     2. Self sign a certificate: we can create a self signed certificate named selfSignedCA.crt using key selfSignedCA.key, valid for some time (1825 >     days for example) with below command
>     1.c) openssl req -new -key selfSignedCA.key -out selfSignedCA.crt -x509 -subj '/O=Teradata/OU=Vantage/OU=MLEngine/CN=*.xyz.teradata.com' -days   >     1825 (here, -subj option have organization's information you infuse in your certificate)
>     OR
>     1.c) openssl req -new -key selfSignedCA.key -out selfSignedCA.crt -x509 -days 1825 (it will prompt you for organization's information you        >     provided in above command with -subj option)

>     OR 

>     you can create you self signed certificate by this shortcut
>     1) openssl req -newkey rsa:2048 -nodes -keyout selfSignedCA.key -x509 -out selfSignedCA.crt -days 1825
> 
# Creating certificate with a CA
> 1. Create public-private key-pair: As we have our own CA (selfSignedCA.crt), we can use this to sign other certificate signing requests.
> I'm going to create new key-pair named server.key with command described in 1.a) and 1.b)
> 1.a) openssl genrsa -des3 -passout file:passFile.txt -out server.key 2048
> 1.b) openssl rsa -passin file:passFile.txt  -in server.key -out server.key
> 1.b.a) openssl rsa -in server.key -pubout -out server.key    (-pubout option exports public key)
> 2. Create a CSR: By providing necessary information, we can create server.csr with key server.key, use below command
> 2.a) openssl req -new -key server.key -out server.csr -subj '/O=ABC/OU=DEF/OU=GHI/CN=beehive'
> 3. Sign CSR with an CA: By using our root CA we can sign this CSR with command 
> openssl x509 -req -in server.csr -CA selfSignedCA.crt -CAkey selfSignedCA.key -set_serial 100 -days 1825 -out server.crt
> OR
> openssl x509 -req -in server.csr -CA selfSignedCA.crt -CAkey selfSignedCA.key -out server.crt -CAcreateserial -days 1825

# 1-way or 2-way?
When client verifies the certificate given by the server but server doesn't care about whom it is responding to, its 1-way SSL authentication. for an example, you visiting websites like youtube.com
But when its required for both server and client to verify each other before starting data transmission between them, Its 2-way SSL authentication. For example, two service of an organization which are suppose to communicate with each other internally. They are going to verify each others certificate signed by some trusted CA. 
# Reference
https://httpd.apache.org/docs/current/mod/mod_ssl.html
http://www.stefanocapitanio.com/configuring-two-way-authentication-ssl-with-apache/
https://www.openlogic.com/blog/mutual-authentication-using-apache-and-web-client
https://www.keycdn.com/blog/openssl-tutorial
https://rietta.com/blog/openssl-generating-rsa-key-from-command/
https://phoenixnap.com/kb/openssl-tutorial-ssl-certificates-private-keys-csrs
https://www.openssl.org/docs/man1.0.2/man1/openssl.html