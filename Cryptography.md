# 🔐 Cryptography in .NET

![Cryptography flow](assets/cryptography-flow.svg)

> Related pages: [BCL](BCL.md) · [Security](Security.md) · [CSharp-Language](CSharp-Language.md) · [Data-Persistence](Data-Persistence.md) · [Testing-Quality](Testing-Quality.md) · [Tools-Ecosystem](Tools-Ecosystem.md)
>
> Wiki navigation: [_Sidebar](_Sidebar.md) · [_Footer](_Footer.md)

Cryptography is the practice of protecting data so that only authorized parties can read, inspect, verify, and trust it. In .NET, the APIs in System.Security.Cryptography provide the building blocks for confidentiality, integrity, authentication, and non-repudiation.

## 🔒 Why Cryptography Matters

Applications often process sensitive information such as customer records, payment tokens, credentials, configuration secrets, and health data. A secure system must protect that data both at rest and in transit. Without a clear encryption and signing strategy, an organization can suffer data loss, compliance violations, and reputational damage.

## 🛡️ Security Goals

Cryptography is commonly used to achieve four goals:

1. Confidentiality
   - Data is made unreadable to anyone who should not read it.
2. Integrity
   - Data cannot be changed without being detected.
3. Authentication
   - The identity of a sender or remote party can be verified.
4. Non-repudiation
   - A sender cannot later deny sending a message or approving a document.

## 🎲 Random Numbers and Key Material

Strong cryptography starts with secure random bytes. Key material, initialization vectors, nonces, and salts all need unpredictability.

The .NET class Random is suitable for simulations and games, but it should not be used for cryptographic keys because it produces predictable values. The recommended API is RandomNumberGenerator.GetBytes.

```csharp
using System;
using System.Security.Cryptography;

var key = RandomNumberGenerator.GetBytes(32);
var nonce = RandomNumberGenerator.GetBytes(12);

Console.WriteLine(Convert.ToBase64String(key));
```

## 🔑 Symmetric Encryption

Symmetric encryption uses the same secret key for encryption and decryption. AES is the recommended modern symmetric algorithm for new .NET applications. An AES key is often paired with an initialization vector or nonce and an encryption mode such as CBC or GCM.

```csharp
using System;
using System.IO;
using System.Security.Cryptography;

public static byte[] Encrypt(byte[] plaintext, byte[] key, byte[] iv)
{
    using var aes = Aes.Create();
    aes.Key = key;
    aes.IV = iv;
    aes.Mode = CipherMode.CBC;
    aes.Padding = PaddingMode.PKCS7;

    using var encryptor = aes.CreateEncryptor(aes.Key, aes.IV);
    using var ms = new MemoryStream();
    using var cs = new CryptoStream(ms, encryptor, CryptoStreamMode.Write);
    cs.Write(plaintext, 0, plaintext.Length);
    cs.FlushFinalBlock();

    return ms.ToArray();
}
```

## ⚡ AES-GCM

AES-GCM is an authenticated encryption mode. It combines encryption with an authentication tag. This helps the receiver confirm that the ciphertext has not been changed and that the same key is being used.

```csharp
using System;
using System.Text;
using System.Security.Cryptography;

var key = RandomNumberGenerator.GetBytes(32);
var nonce = RandomNumberGenerator.GetBytes(12);
var associatedData = Encoding.UTF8.GetBytes("customer-123");
var plaintext = Encoding.UTF8.GetBytes("Order 1042 was approved");

var ciphertext = new byte[plaintext.Length];
var tag = new byte[16];

using var aesGcm = new AesGcm(key);
aesGcm.Encrypt(nonce, plaintext, ciphertext, tag, associatedData);
```

## 🔓 Asymmetric Encryption and RSA

Symmetric encryption is fast, but it requires the same key to be shared safely. Asymmetric encryption solves this by using a key pair. A public key can be shared, while a private key remains private to the receiver.

RSA is the common .NET public-key mechanism. The RSA algorithm is slower and has limits on message size, so it is typically used to encrypt a symmetric key or to verify a signature.

```csharp
using System;
using System.Security.Cryptography;

var rsa = RSA.Create(2048);
var publicKey = rsa.ExportSubjectPublicKeyInfo();
var plaintext = Encoding.UTF8.GetBytes("payment-token");

var encrypted = rsa.Encrypt(plaintext, RSAEncryptionPadding.OaepSHA256);
```

## 🧮 Hashing and HMAC

A hash function takes data and produces a fixed-size digest. A small change in the input should produce a completely different digest. Hashes are used for integrity verification and password-related workflows.

SHA-256 is preferred for most new systems. Passwords should not be stored as plain hashes; a password-based key derivation process should be used instead.

HMAC combines a hash function with a secret key. This creates a key-dependent digest that can serve as an integrity and authentication check.

```csharp
using System;
using System.Text;
using System.Security.Cryptography;

var key = RandomNumberGenerator.GetBytes(32);
var data = Encoding.UTF8.GetBytes("customer-order-1042");

using var hmac = new HMACSHA256(key);
var hash = hmac.ComputeHash(data);
```

## ✍️ Digital Signatures

A digital signature lets a sender prove ownership of a private key and confirm that the signed message has not been changed. Public-key verification then checks the signature.

This pattern is useful for system messages, software artifacts, invoices, and audit trails.

## 🗝️ Key Protection

A key should never be stored as plain text in source code or configuration files. In Windows applications, ProtectedData can encrypt local secrets using the Windows Data Protection API. In cross-platform applications, a key vault, secret manager, or managed secure store is preferred.

## 🌍 Real-World Scenario

A retail payment service receives an order message from an online store. The payload includes the customer identifier, order details, shipping address, and payment token. The service must protect that payload while also proving that the payload came from a trusted sender and was not modified.

A practical workflow is:

1. Create a unique AES-GCM session key and nonce.
2. Encrypt the payload with AES-GCM and capture the authentication tag.
3. Wrap the AES key using the receiver's RSA public key.
4. Attach a SHA-256 or HMAC integrity check over the payload metadata.
5. Store the private key and sensitive key material in a secure store or vault.

Example envelope:

```text
OrderEnvelope
  recipientPublicKey = ...
  wrappedSessionKey = RSA.Encrypt(aesKey)
  nonce = 12 random bytes
  ciphertext = AES-GCM(orderPayload)
  tag = AES-GCM authentication tag
```

This hybrid approach combines the high-speed confidentiality of AES with the key distribution model of RSA, while adding integrity and authentication checks.

## ✅ Practical Recommendations

- Use RandomNumberGenerator for keys, nonces, and salts.
- Prefer AES-GCM for new symmetric encryption needs.
- Use RSA for key wrapping, signatures, and public-key verification.
- Use SHA-256 or HMAC for integrity checks.
- Use a password-based key derivation function for password storage.
- Store long-lived secrets in a vault, managed secret store, or protected local OS mechanism.

## 📌 Summary

Cryptography in .NET is best understood as a collection of composable primitives. Random numbers provide entropy. Symmetric encryption protects data cheaply and quickly. Asymmetric encryption supports secure key distribution. Hashes and HMACs provide integrity. Digital signatures provide authenticity and non-repudiation. In real applications, these primitives are combined into a secure envelope that protects sensitive data.
