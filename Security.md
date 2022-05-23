### encode vs encrypt vs hash
- **Encoding** is a process of conversion of data from one format to another.
  - The main aim of encoding is to transform data into a form that is readable by most of the systems or that can be used by any external process.
  - It can’t be used for securing data, various publicly available algorithms are used for encoding.
  - `Example: ASCII, BASE64, UNICODE`
- **Encryption** is a process to convert the information into a cipher(AES encryption or RSA encryption) using secret keys, to maintain the confidentiality.
  - Which is used for transferring private data, for example sending a combination of username and password over the internet for email login.
  - `Ex: Authenticate the systems such as: NPM, Internal systems`
  - There are two types of encryption algorithms – **symmetric and asymmetric encryption**.
    - In case of symmetric encryption data is encoded and decoded with the help of same key, for example AES (Advanced Encryption Standard) encryption algorithm.
    - In case of asymmetric encryption algorithm, data is encrypted with help of two keys, namely public and private key, for example. [RSA (Rivest-Shamir-Adleman) algorithm](https://www.geeksforgeeks.org/rsa-algorithm-cryptography/)
- **Hashing** is a technique to ensure the integrity of the data by converting it into a fixed-length string.
  - Data once hashed is non-reversible.
  - `Example: MD5, SHA256`
  - Ex: WhatsApp data conversation.

----------------------------------------------------------------------------------------------------------------------------------------
### Cross-Origin Resource Sharing (CORS)
- Cross-Origin Resource Sharing CORS is an HTTP-header based mechanism that allows a server to indicate any origins (domain, scheme, or port) other than its own from which a browser should permit loading resources.
- For an example **server A** is request data from **server B** using `XMLHttpRequest` for security reasons, browsers restrict cross-origin HTTP requests initiated from scripts.
----------------------------------------------------------------------------------------------------------------------------------------
### HTTP vs. HTTPS
- HTTPS is HTTP with encryption. The only difference between the two protocols is that HTTPS uses TLS (SSL) to encrypt normal HTTP requests and responses. As a result, HTTPS is far more secure than HTTP. A website that uses HTTP has http:// in its URL, while a website that uses HTTPS has https://.

----------------------------------------------------------------------------------------------------------------------------------------
### HTTP
- HTTP stands for Hypertext Transfer Protocol, and it is a protocol. 
– HTTP used for transferring data over a network. 
- Most information that is sent over the Internet, including website content and API calls, uses the HTTP protocol. 
- There are two main kinds of HTTP messages: requests and responses.
  - HTTP Request: If a user clicks on a hyperlink
  - HTTP Response: Response to the user action

----------------------------------------------------------------------------------------------------------------------------------------
### SSL
- An SSL certificate is a digital certificate that authenticates a website's identity and enables an encrypted connection. SSL stands for Secure Sockets Layer, a security protocol that creates an encrypted link between a web server and a web browser.
- Organizations uses SSL certificates to their websites to secure online transactions and keep customer information private and secure.

----------------------------------------------------------------------------------------------------------------------------------------
### SSL vs HTTPS
- Both HTTPS and SSL perform the same thing of making the online transactions and conversations to be more secure and encrypted over the Internet. HTTPS and SSL are similar things but not the same.
- HTTPS basically a standard Internet protocol that makes the online data to be encrypted and is a more advanced and secure version of the HTTP protocol.
- SSL is a part of the HTTPS protocol that performs the encryption of the data.

----------------------------------------------------------------------------------------------------------------------------------------
###

----------------------------------------------------------------------------------------------------------------------------------------
###

----------------------------------------------------------------------------------------------------------------------------------------
###

----------------------------------------------------------------------------------------------------------------------------------------
###

----------------------------------------------------------------------------------------------------------------------------------------
###

----------------------------------------------------------------------------------------------------------------------------------------
###

----------------------------------------------------------------------------------------------------------------------------------------
###

----------------------------------------------------------------------------------------------------------------------------------------
###

----------------------------------------------------------------------------------------------------------------------------------------
