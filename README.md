# Universal Resolver Driver: did:definitiveid

This is a [Universal Resolver](https://github.com/decentralized-identity/universal-resolver/) driver for **did:definitiveid** identifiers.

## Specifications

- [Decentralized Identifiers](https://www.w3.org/TR/did-core/)
- [did:definitiveid Method Specification](https://github.com/davidgarciavargroupiberia/did-definitiveid-method-spec/blob/main/spec.md)

## Example DIDs

```
did:definitiveid:bV9echGYLPYWPYgGNwRbHo
did:definitiveid:x9Kmtiaq1i5qt5QsaWKvCU
did:definitiveid:zZCKYq5d7LkuUT5357WhmS
```

## Build and Run (Docker)

```bash
docker build -f ./docker/Dockerfile . -t davidgbvargroup/uni-resolver-driver-did-definitiveid
docker run -p 8080:8080 davidgbvargroup/uni-resolver-driver-did-definitiveid
curl -X GET http://localhost:8080/1.0/identifiers/did:definitiveid:bV9echGYLPYWPYgGNwRbHo
```

## Build (native)

```bash
npm install
npm start
```

## Driver Environment Variables

The driver recognizes the following environment variables:

### `PORT`

- **Description**: HTTP port for the driver service
- **Default value**: `8080`

### `BASE_URL`

- **Description**: Base URL of the DefinitiveID API endpoint
- **Default value**: `https://definitiveid.wsg127.com`

## Driver Metadata

The driver returns the following metadata in addition to a DID document:

### Resolution Metadata

- **contentType**: `application/did+ld+json`
- **pattern**: DID must match `^did:definitiveid:[a-zA-Z0-9]{22}$`

## Method-Specific Information

The `did:definitiveid` method is a **read-only** DID method that provides decentralized identity resolution through the DefinitiveID infrastructure.

### Key Characteristics:

- **Infrastructure**: DefinitiveID platform
- **Resolution**: Read-only via DefinitiveID API
- **Format**: 22 alphanumeric character identifier
- **Key Type**: ECDSA P-256 (ES256)

### DID Syntax

```
did:definitiveid:<identifier>
```

Where `<identifier>` is a 22-character alphanumeric string (case-sensitive).

**Examples:**
- `did:definitiveid:bV9echGYLPYWPYgGNwRbHo`
- `did:definitiveid:x9Kmtiaq1i5qt5QsaWKvCU`
- `did:definitiveid:zZCKYq5d7LkuUT5357WhmS`

### Resolution Endpoint

The driver connects to:
```
GET https://definitiveid.wsg127.com/definitiveid_services/rest/Public/Identity/{did}
```

## Architecture

```
Universal Resolver → Driver (Node.js) → DefinitiveID API → DID Document
```

### Components

- **index.js**: Express server handling HTTP resolution requests
- **service/DefaultService.js**: Core resolution logic connecting to DefinitiveID API
- **Dockerfile**: Container configuration for deployment

## Response Format

### Successful Resolution

```json
{
  "@context": "https://www.w3.org/ns/did/v1",
  "id": "did:definitiveid:bV9echGYLPYWPYgGNwRbHo",
  "verificationMethod": [
    {
      "id": "did:definitiveid:bV9echGYLPYWPYgGNwRbHo#keys-1",
      "type": "JsonWebKey2020",
      "controller": "did:definitiveid:bV9echGYLPYWPYgGNwRbHo",
      "publicKeyJwk": {
        "kty": "EC",
        "crv": "P-256",
        "x": "...",
        "y": "...",
        "use": "sig"
      }
    }
  ],
  "assertionMethod": [
    "did:definitiveid:bV9echGYLPYWPYgGNwRbHo#keys-1"
  ],
  "service": [
    {
      "id": "did:definitiveid:bV9echGYLPYWPYgGNwRbHo#service-1",
      "type": "DIDResolutionService",
      "serviceEndpoint": "https://definitiveid.wsg127.com/definitiveid_services/rest/Public/Identity"
    }
  ]
}
```

### Error Responses

```json
{
  "error": "notFound",
  "message": "DID not found in registry"
}
```

```json
{
  "error": "invalidDid",
  "message": "DID must start with did:definitiveid:"
}
```

```json
{
  "error": "invalidDid",
  "message": "DID must match pattern: did:definitiveid:<22 alphanumeric characters>"
}
```

## Testing

### Unit Tests

```bash
npm test
```

### Integration Testing

```bash
# Start the driver
docker-compose up

# Test resolution of example DIDs
curl -X GET http://localhost:8080/1.0/identifiers/did:definitiveid:bV9echGYLPYWPYgGNwRbHo
curl -X GET http://localhost:8080/1.0/identifiers/did:definitiveid:x9Kmtiaq1i5qt5QsaWKvCU
curl -X GET http://localhost:8080/1.0/identifiers/did:definitiveid:zZCKYq5d7LkuUT5357WhmS
```

## Contributing

Contributions are welcome! Please ensure:

1. All tests pass before submitting PR
2. Docker image builds successfully
3. Driver resolves all example DIDs
4. Documentation is updated accordingly

## Contact

**Maintainer**: David Garcia Beatove  
**Email**: david.garciab@vargroupiberia.com  
**Organization**: VarGroup Iberia

## License

Apache License 2.0

## Additional Resources

- [W3C DID Core Specification](https://www.w3.org/TR/did-core/)
- [W3C DID Resolution Specification](https://www.w3.org/TR/did-resolution/)
- [Universal Resolver](https://github.com/decentralized-identity/universal-resolver)
- [W3C DID Specification Registries](https://www.w3.org/TR/did-spec-registries/)