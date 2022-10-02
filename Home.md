# Codex wiki

For the moment, this page will just be used to save quick notes about stuff to be reviewed later.

## certificates

### Sample 1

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

### Using PEM format

Create the certificate with:

```bash
openssl req -x509 -newkey rsa:4096 -keyout private.pem -out public.crt -days 3650 -nodes
```

This will:

- Create a self signed x509 certificate, using a 4096 byte RSA algorithm.
- Write the private key as `private.pem`.
- Write the public certificate as `public.crt`.
- The expiration value is set to 10 years.
- The key file is not encrypted (nodes).

We can create a p12 keystore file (containing both the certificate and the private key) with:

```bash
openssl pkcs12 -export -out keyStore.p12 -inkey private.pem -in public.crt
```

## Spring cloud gateway

+ https://www.baeldung.com/spring-cloud-gateway
+ https://www.baeldung.com/spring-cloud-custom-gateway-filters

## Sample .editorconfig file

```
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2
max_line_length = 80

[*.md]
trim_trailing_whitespace = false

[*.java]
ij_java_align_multiline_parameters = false
```

## Jersey thread binding to spring

```java
ServletContextHandler sch = new ServletContextHandler(0);
// ...
EnumSet<DispatcherType> request = EnumSet.of(REQUEST);
sch.addFilter(RequestContextFilter.class, "/*", request);
```
