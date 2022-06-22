# Codex wiki

For the moment, this page will just be used to save quick notes about stuff to be reviewed later.

## Creating certificates

```bash
keytool -genkey -validity 3650 -alias devcert -keyalg RSA \
  -keypass jengapwd -storepass s3cr3t \
  -storetype JKS \
  -dname "CN=localhost, OU=R&D, O=codex" \
  -ext "SAN=IP:127.0.0.1,DNS:localhost" \
  -keystore devcert.jks
```

Content can be checked with:
```bash
keytool -v -list -keystore devcert.jks -storepass devcertpwd
```

## Spring cloud gateway

+ https://www.baeldung.com/spring-cloud-gateway
+ https://www.baeldung.com/spring-cloud-custom-gateway-filters
