```
openssl genrsa -des3 -out myCA.key 2048
openssl req -x509 -new -nodes -key myCA.key -sha256 -days 1825 -out myCA.pem
```

Windows7: certutil –addstore -enterprise –f "Root" <pathtocertificatefile>

```
openssl genrsa -out dev.mergebot.com.key 2048
openssl req -new -key dev.mergebot.com.key -out dev.mergebot.com.csr
```

dev.mergebot.com.ext:
```
authorityKeyIdentifier=keyid,issuer
basicConstraints=CA:FALSE
keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = dev.mergebot.com
DNS.2 = dev.mergebot.com.192.168.1.19.xip.io
```

`openssl x509 -req -in cert.csr -CA ca-cert.pem -CAkey ca-cert.key -CAcreateserial -out cert.crt -days 1825 -sha256 -extfile cert.ext`

### Get cert from server:
```
echo -n | openssl s_client -connect HOST:PORTNUMBER | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > out.crt
```

### Java import CA
```
keytool -alias server_name -import -noprompt -trustcacerts -file server_name.crt -keystore cacerts -storepass changeit
```