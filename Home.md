# Codex wiki

For the moment, this page will just be used to save quick notes about stuff to be reviewed later.

## certificates

### Certificate fields


Key | Field name | Description | Example
-- | -- | -- | --
CN | Common Name | This is fully qualified domain name that you wish to secure | *.wikipedia.org
O | Organization Name | Usually the legal name of a company or entity and should include any suffixes such as Ltd., Inc., or Corp. | Wikimedia Foundation, Inc.
OU | Organizational Unit | Internal organization department/division name | IT
L | Locality | Town, city, village, etc. name | San Francisco
ST | State | Province, region, county or state. This should not be abbreviated (e.g. West Sussex, Normandy, New Jersey). | California
C | Country | The two-letter ISO code for the country where your organization is located | US
EMAIL | Email Address | The organization contact, usually of the certificate administrator or IT department |  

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

or 
```bash
openssl x509 -in public.crt -text
```

### Using PEM format

Create the certificate with:

```bash
openssl req -x509 -newkey rsa:4096 -keyout private.pem -out public.crt -days 3650 -nodes
```

or, using a non-interactive request:

```bash
openssl req -x509 -newkey rsa:4096 -keyout private.pem -out public.crt -days 3650 -nodes -subj "/C=ES/ST=Madrid/O=Development/CN=localhost"
```

This will:

- Create a self signed x509 certificate, using a 4096 byte RSA algorithm.
- Write the private key as `private.pem`.
- Write the public certificate as `public.crt`.
- The expiration value is set to 10 years.
- The key file is not encrypted. To use a password, remove the -nodes option.

We can create a p12 keystore file (containing both the certificate and the private key) with:

```bash
openssl pkcs12 -export -out keyStore.p12 -inkey private.pem -in public.crt
```

We can check the certificate info with:
```bash
openssl x509 -in public.crt -text
```

### Create certificates, all in one

```bash
# Create a private key and public certificate, with password 's3cr3t' (check -passout option for more secure methods)
openssl req -x509 -newkey rsa:4096 -keyout private.pem -out public.crt -days 3650 -passout pass:"s3cr3t" -subj "/C=ES/ST=Madrid/O=Development/CN=localhost"
# Create a pkcs12 format file, with the created private/public values. This will ask the pem file password, and to create the p12 password.
openssl pkcs12 -export -out keyStore.p12 -inkey private.pem -in public.crt -password pass:"s3cr3t"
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
