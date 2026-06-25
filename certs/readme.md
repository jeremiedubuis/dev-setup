# Root CA
CA Authority Passphrase: heraw


# Generating SSL Authority and Certificate

## Create Authority key and pem
```
$ openssl genrsa -des3 -out heraw-ca.key 2048
$ openssl req -new -x509 -extensions v3_ca -keyout heraw-ca.key -out heraw-ca.crt -days 1825
```

## Create certificate

```
$ openssl genrsa -out dev.heraw.com.key 2048
$ openssl req -new -key dev.heraw.com.key -out dev.heraw.com.csr
```

Create configuration file for cert request: 

heraw-extfile.cnf
```
# Extensions to add to a certificate request
basicConstraints       = CA:FALSE
authorityKeyIdentifier = keyid:always, issuer:always
keyUsage               = nonRepudiation, digitalSignature, keyEncipherment, dataEncipherment
subjectAltName         = @alt_names
[ alt_names ]
DNS.1 = *.heraw.com
```

```
openssl x509 -req -in dev.heraw.com.csr -CA heraw-ca.crt -CAkey heraw-ca.key -CAcreateserial -out dev.heraw.com.crt -days 730 -sha256 -extfile heraw-extfile.cnf
```

# Add CA Authority from browser

## Add CA Authority from browser: Windows
For windows go to the security tab of your browser and import certfiicates. Go to the root certification authority tab and add "heraw-ca.crt"
