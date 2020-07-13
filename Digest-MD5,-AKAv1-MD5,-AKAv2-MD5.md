# Digest Authentication
## Basic digest with no QOP (Quality Of Protection)

HA1 = MD5(username:realm:password)

HA2 = MD5(method:digestURI)

response = MD5(HA1:nonce:HA2)

## Digest with qop=auth

HA1 = MD5(username:realm:password)

HA2 = MD5(method:digestURI)

response = MD5(HA1:nonce:nonceCount:cnonce:qop:HA2)

## Digest with qop=auth-int

HA1 = MD5(username:realm:password)

HA2 = MD5(method:digestURI:MD5(entityBody))

response = MD5(HA1:nonce:nonceCount:cnonce:qop:HA2)

### Resume:
If QOP value is 'auth' or 'auth-int' response calculation will be different from unspecified QOP. 'auth' and 'auth-int' are different in HA2 calculation.

# HA1 password and PRF
PRF stands for Pseudo Random Function and MD5 in this case.
Difference between basic Digest, AKAv1 digest and AKAv2 digest is a password in HA1.

## Digest HA1 password
Basic Digest uses a password provided by user:

`password = "userSecret"`

## AKAv1 HA1 password
AKAv1 uses plain expected result (XRES) as a password:

`password = XRES`

## AKAv2 HA1 password
AKAv2 uses value calculated this way:

`password = PRF(XRES||IK||CK,"http-digest-akav2-password")`

PRF is HMAC-MD5 in this case. So HMAC needs to be created from concatenation of XRES||IK||CK and then updated with a string "http-digest-akav2-password"
