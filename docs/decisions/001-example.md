# ADR-001: Authentication Strategy

**Status**: Accepted
**Date**: 2026-01-15
**Deciders**: Engineering Team

<!--
  ANNOTATION: This is an example ADR showing the format.
  ADRs document the "why" behind architectural decisions.
  They help future developers (and AI assistants) understand
  the reasoning without re-debating the same decisions.
-->

## Context

We need to implement user authentication for our application. The system requires:
- Secure user login/logout
- Session management
- Integration with our REST API
- Support for mobile applications

Options considered:
1. **Session-based auth** - Traditional server-side sessions with cookies
2. **JWT (JSON Web Tokens)** - Stateless tokens stored client-side
3. **OAuth 2.0 with external provider** - Delegate to Google, GitHub, etc.

## Decision

We chose **JWT with refresh tokens** for authentication.

## Rationale

### Why JWT?

1. **Stateless**: No server-side session storage needed
2. **Scalability**: Works seamlessly across multiple server instances
3. **Mobile-friendly**: Easy to implement in mobile apps
4. **Self-contained**: Token carries user info, reducing DB lookups

### Why not Session-based?

- Requires shared session storage (Redis) for multiple servers
- Cookie handling is complex for mobile apps
- Additional infrastructure overhead

### Why not OAuth-only?

- Many users prefer email/password authentication
- We need offline capability for mobile
- Third-party dependency for core functionality
- However, we may add OAuth as an *additional* option later

### Comparison

| Factor | Sessions | JWT | OAuth Only |
|--------|----------|-----|------------|
| Scalability | Needs Redis | Stateless | Stateless |
| Mobile Support | Complex | Easy | Easy |
| Setup Complexity | Medium | Low | Low |
| Self-hosted | Yes | Yes | No |
| Revocation | Easy | Harder | Easy |

## Consequences

### Positive

- Simplified deployment (no session store)
- Easy mobile app integration
- Standard library support in all languages
- Can be implemented incrementally

### Negative

- Token revocation requires blocklist or short expiry
- Token size larger than session ID
- Must implement refresh token rotation

### Neutral

- Need to decide on token expiry times
- Need to implement secure token storage on client

## Implementation Notes

### Token Structure

```typescript
// Access token (short-lived: 15 minutes)
{
  sub: "user-uuid",
  org: "org-uuid",
  role: "ADMIN",
  exp: 1706000000,
  iat: 1706000000
}

// Refresh token (long-lived: 7 days)
{
  sub: "user-uuid",
  type: "refresh",
  family: "family-uuid",  // For rotation detection
  exp: 1706600000
}
```

### Security Measures

1. Access tokens expire in 15 minutes
2. Refresh tokens expire in 7 days
3. Refresh token rotation (new refresh token on each use)
4. Refresh token family tracking (detect reuse attacks)
5. HTTPS only in production

### Token Storage

- **Web**: Access token in memory, refresh token in httpOnly cookie
- **Mobile**: Both tokens in secure storage (Keychain/Keystore)

---

*Related: ADR-005 (if exists) for OAuth integration decision*
