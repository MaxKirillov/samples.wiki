# AKAv1-MD5/AKAv2-MD5 Digest essentials
AKA = Authentication and Key Agreement

## Digest MD5 itself
### Basic digest with no QOP (Quality Of Protection)

HA1 = MD5(username:realm:password)

HA2 = MD5(method:digestURI)

response = MD5(HA1:nonce:HA2)

### Basic digest with qop=auth

HA1 = MD5(username:realm:password)

HA2 = MD5(method:digestURI)

response = MD5(HA1:nonce:nonceCount:cnonce:qop:HA2)

### Basic digest with qop=auth-int

HA1 = MD5(username:realm:password)

HA2 = MD5(method:digestURI:MD5(entityBody))

response = MD5(HA1:nonce:nonceCount:cnonce:qop:HA2)

### Resume:
If QOP value is 'auth' or 'auth-int' response calculation will be different from unspecified QOP. 'auth' and 'auth-int' QOP difference in HA2 calculation.

## HA1 password
Difference between basic MD5 digest, AKAv1-MD5 digest and AKAv2-MD5 digest is a password in HA1.

### MD5 HA1 password
Basic MD5 digest uses a password provided by user:

`password = "userSecret"`

### AKAv1-MD5 HA1 password
AKAv1 uses plain expected result (XRES) as a password:

`password = XRES`

### Digest HA1 AKAv2-MD5 password
AKAv2-MD5 uses value calculated this way:

`password = PRF(XRES||IK||CK,"http-digest-akav2-password")`

PRF is HMAC-MD5 in this case. So HMAC needs to be created from concatenation of XRES||IK||CK and then updated with a string "http-digest-akav2-password"

