# MCP Gateway

Open-source, self-hosted infrastructure for distributed Model Context Protocol (MCP) services, written in Rust.

MCP Gateway separates public MCP connectivity from tool execution. A generic Control Plane exposes MCP endpoints and handles OAuth, while independently configured Data Planes provide tools and access to local services.

## Architecture

```text
MCP clients / AI agents
          |
     HTTPS / OAuth
          |
     Control Plane
          |
   Secure outbound connections
      /          \
Data Plane A   Data Plane B
      |          |
 Configurable tools and services
```

### Control Plane

- MCP endpoint exposure and OAuth authentication.
- Instance identity, authorization, connection management and request routing.
- Dynamic capability discovery from connected Data Planes.
- No predefined tools or application-specific business logic.

### Data Plane

- Configuration-driven tool registration and execution.
- Integration with APIs, databases and existing applications.
- Outbound connectivity to the Control Plane.
- Local access policies and data ownership.

New tools should be deployable without modifying or rebuilding the Control Plane.

## Design goals

Self-hosted, application-agnostic, cross-platform and extensible. Application data stays at its source; only authorized requests and responses traverse the gateway.

## Development status

Early development. The public repository is being prepared from an existing Rust foundation. The upstream foundation includes persistent Ed25519 identity, X25519/HKDF, encrypted payloads, RPC envelopes, WebSocket transport, signed channels, JWT/JWKS validation and Keycloak integration. These components are not yet imported into this repository.

The standalone Control Plane, configurable Data Plane and complete MCP runtime are planned, not production-ready.

## Planned repository structure

```text
controlplane/
dataplane/
crates/
config/
examples/
docs/
tests/
Cargo.toml
```

Both components will share a Rust workspace and be independently deployable.

## Roadmap

- [ ] Import and audit the reusable Rust foundation.
- [ ] Implement standalone Control Plane and Data Plane.
- [ ] Implement configuration-driven tools and dynamic capability routing.
- [ ] Validate end-to-end MCP and OAuth interoperability.
- [ ] Provide deployment examples, automated tests and container images.
- [ ] Document extension interfaces and operational monitoring.

## Contributing

Issues, architectural discussions, integration examples and contributions are welcome as the project develops.

## License

Apache License 2.0 is the intended license for the public release.
