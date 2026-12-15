
# MedDefense SAML SSO Configuration Reference

## Realm Configuration Summary

MedDefense uses Keycloak as its Identity Provider (IdP) to centralize user authentication. The configured realm is `meddefense`, which manages the identities and authentication settings for MedDefense Health Systems.

The realm configuration is based on the provided Keycloak JSON export.

| Configuration | Value |
|---|---|
| Realm | `meddefense` |
| Display Name | MedDefense Health Systems |
| Enabled | `true` |
| SSO Session Idle Timeout | 1800 seconds (30 minutes) |
| Brute Force Protection | Enabled |
| Failure Factor | 5 failed attempts |

### Security Configuration

- **Session Idle Timeout:** Users are logged out after 30 minutes of inactivity. This reduces the risk of unauthorized access through unattended sessions.
- **Brute Force Protection:** Keycloak enables protection against repeated login attempts.
- **Failure Factor:** The configured threshold is 5 failed attempts. This helps protect accounts against password-guessing attacks.
- **Realm Isolation:** The `meddefense` realm separates MedDefense users and clients from other Keycloak realms.

## Client Configuration Summary

The service provider (SP) is registered in Keycloak as `meddefense-portal`.

The client uses the SAML 2.0 protocol to exchange authentication information between Keycloak and the MedDefense application.

| Configuration | Value |
|---|---|
| Client ID | `meddefense-portal` |
| Protocol | SAML 2.0 |
| Enabled | `true` |
| Redirect URI | `http://localhost:5000/*` |
| Assertion Consumer Service (ACS) URL | `http://localhost:5000/saml/acs` |
| NameID Format | Email |
| Assertion Signature | Enabled |
| Server/Document Signature | Enabled |
| Attribute Mapper | `MedDefenseRole` |

### Important SAML Settings

- **NameID Format:** Email is used as the unique user identifier in the SAML assertion.
- **Assertion Signature:** The SAML assertion is configured to be signed.
- **Server Signature:** The SAML response/document is configured to be signed.
- **ACS URL:** The Assertion Consumer Service receives the SAML response after successful authentication.
- **Attribute Mapper:** `MedDefenseRole` transfers the user's MedDefense role from Keycloak to the service provider.

The configured redirect URI uses a localhost wildcard for the lab environment. In production, it should be restricted to the exact approved application URLs and HTTPS endpoints.

## Test Users and Role Attributes

Two test users are configured in the MedDefense realm.

| Username | Email | MedDefenseRole |
|---|---|---|
| `d.walsh` | d.walsh@meddefense.internal | `clinical_staff` |
| `r.kim` | r.kim@meddefense.internal | `it_security` |

Both accounts are enabled in the provided Keycloak configuration.

### Role Mapping

The `MedDefenseRole` attribute is configured through a SAML protocol mapper.

It takes the user's `MedDefenseRole` attribute from Keycloak and includes it in the SAML assertion.

The two roles represent different responsibilities:

- **clinical_staff:** Identifies users who require clinical application access.
- **it_security:** Identifies users who require IT security-related access.

The service provider can use these attributes to determine which application permissions should be granted to each user.

For example, D. Walsh receives the `clinical_staff` role, while R. Kim receives the `it_security` role.

The application must enforce the corresponding permissions through its own authorization rules. Receiving a role attribute does not automatically grant access unless the SP maps and validates it correctly.

## Annotated SAML Assertion: d.walsh

The provided SAML response for D. Walsh was issued by the MedDefense Keycloak realm.

It contains the user's identity, authentication information, role attributes and validity conditions.

### SAML Assertion Evidence

The following annotated excerpts are taken from the provided `saml_assertion_d_walsh.xml` file.

### 1. Issuer

```xml
<saml:Issuer>
  http://localhost:8080/realms/meddefense
</saml:Issuer>
```

**Explanation:** The Issuer identifies the Identity Provider that generated the SAML response and assertion.

In this example, the issuer is the MedDefense Keycloak realm.

The service provider must verify that the issuer matches its registered and trusted Identity Provider.

### 2. NameID

```xml
<saml:Subject>
  <saml:NameID
    Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">
    d.walsh@meddefense.internal
  </saml:NameID>
</saml:Subject>
```

**Explanation:** NameID identifies the authenticated user.

Here, D. Walsh is identified by their MedDefense email address.

The service provider uses this identifier to associate the SAML authentication with the correct local user account.

### 3. Conditions

```xml
<saml:Conditions
  NotBefore="2026-04-28T09:14:55Z"
  NotOnOrAfter="2026-04-28T09:20:00Z">

  <saml:AudienceRestriction>
    <saml:Audience>meddefense-portal</saml:Audience>
  </saml:AudienceRestriction>

</saml:Conditions>
```

**Explanation:** Conditions define when and where the assertion is valid.

The service provider must check these conditions before accepting the assertion.

The audience restriction ensures that the assertion is intended for `meddefense-portal`.

### 4. NotBefore

```xml
NotBefore="2026-04-28T09:14:55Z"
```

**Explanation:** This specifies the earliest time when the assertion becomes valid.

The service provider must reject the assertion if it is received before this time, allowing only for an explicitly configured clock-skew tolerance.

### 5. NotOnOrAfter

```xml
NotOnOrAfter="2026-04-28T09:20:00Z"
```

**Explanation:** This specifies when the assertion expires.

The service provider must reject the assertion at or after this time.

The provided assertion has a short validity window, reducing the time available for an attacker to reuse stolen authentication information.

The SubjectConfirmationData also contains a NotOnOrAfter expiration time and identifies the expected recipient.

### 6. AuthnStatement

```xml
<saml:AuthnStatement
  AuthnInstant="2026-04-28T09:14:58Z"
  SessionIndex="_session-dwalsh-001">

  <saml:AuthnContext>
    <saml:AuthnContextClassRef>
      urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport
    </saml:AuthnContextClassRef>
  </saml:AuthnContext>

</saml:AuthnStatement>
```

**Explanation:** AuthnStatement describes the authentication event.

It records when the user authenticated and provides a SessionIndex to identify the SAML session.

The authentication context indicates password-based authentication over a protected transport.

### 7. AttributeStatement

```xml
<saml:AttributeStatement>

  <saml:Attribute Name="MedDefenseRole">
    <saml:AttributeValue>clinical_staff</saml:AttributeValue>
  </saml:Attribute>

  <saml:Attribute Name="email">
    <saml:AttributeValue>
      d.walsh@meddefense.internal
    </saml:AttributeValue>
  </saml:Attribute>

</saml:AttributeStatement>
```

**Explanation:** AttributeStatement contains additional information about the authenticated user.

In this example, it provides:

- MedDefenseRole: `clinical_staff`
- Email: `d.walsh@meddefense.internal`

The service provider uses the role attribute to map the user to the appropriate application permissions.

### 8. Signature

```xml
<ds:Signature>
  <ds:SignedInfo>
    <ds:Reference URI="#_assert-dwalsh-001"/>
  </ds:SignedInfo>
  <ds:SignatureValue>
    SIMULATED_SIGNATURE_VALUE_FOR_LAB_ONLY
  </ds:SignatureValue>
</ds:Signature>
```

**Explanation:** The Signature provides cryptographic protection for the signed SAML content.

It allows the service provider to verify that the signed content has not been modified and that it was signed using a trusted signing key.

The reference points to the assertion ID `_assert-dwalsh-001`.

**Important lab observation:** The provided signature value is explicitly marked as simulated. It is not a real cryptographic signature and cannot be used to demonstrate successful signature verification.

### R. Kim Assertion Comparison

The second provided assertion belongs to R. Kim.

It follows the same SAML structure as D. Walsh's assertion, but contains different identity and role information.

| Element | D. Walsh | R. Kim |
|---|---|---|
| NameID | d.walsh@meddefense.internal | r.kim@meddefense.internal |
| Role | clinical_staff | it_security |
| Assertion ID | `_assert-dwalsh-001` | `_assert-rkim-001` |
| Session Index | `_session-dwalsh-001` | `_session-rkim-001` |
| Audience | meddefense-portal | meddefense-portal |

This demonstrates how one centralized Identity Provider can authenticate different users and provide different role attributes depending on their responsibilities.

## Assertion Expiration and Replay Prevention

SAML assertions have a limited validity period to reduce the risk of unauthorized reuse.

In the D. Walsh example, the assertion becomes valid at `2026-04-28 09:14:55 UTC` and expires at `2026-04-28 09:20:00 UTC`.

The service provider must reject expired assertions and assertions received before their validity period.

Replay attacks occur when an attacker captures a previously issued SAML response and attempts to reuse it to gain unauthorized access.

To prevent this, the service provider should:

- Validate the assertion's NotBefore and NotOnOrAfter conditions.
- Check that the audience matches the intended service provider.
- Verify that the recipient and destination match the registered ACS URL.
- Validate the cryptographic signature.
- Maintain a cache of previously processed response and assertion IDs and reject duplicates.
- Use appropriate clock synchronization and a limited clock-skew tolerance.
- Enforce one-time processing of authentication responses.

A short expiration time alone does not prevent replay attacks. Combining expiration checks with unique assertion IDs and replay detection provides stronger protection.

## Assertion Signing Risk Explanation

SAML signatures are important because they protect the integrity and authenticity of authentication information exchanged between the Identity Provider and the service provider.

Without proper signature validation, an attacker could potentially modify the assertion's subject, email address or role attributes.

For example, an attacker could attempt to change the `MedDefenseRole` value from `clinical_staff` to `it_security` to gain access to resources intended for IT security personnel.

To reduce this risk, MedDefense must ensure that:

- Assertions are signed by the trusted Identity Provider.
- SAML responses/documents are signed as required by the configured integration.
- The service provider verifies signatures using the trusted Keycloak signing certificate.
- The service provider rejects invalid or missing signatures.
- The signing certificate is securely managed and periodically reviewed.
- Secure signature algorithms are used.
- The application validates the exact signed assertion it consumes, preventing XML signature wrapping attacks.

The Keycloak export enables both assertion signing and server/document signing.

However, the provided XML files contain simulated signature values. Therefore, the configuration demonstrates the intended signing setup, but does not prove that the sample signatures are cryptographically valid.

## Off-Boarding and Centralized Identity Impact

Before implementing SSO, MedDefense employees authenticate separately to Epic, PACS, the pharmacy system and the clinical communication platform.

When an employee leaves the organization, administrators must disable the employee's account individually in each system.

This creates a security risk because one or more accounts may remain active if the off-boarding process is incomplete.

The incident highlighted this problem when two former employees still had active Epic accounts after leaving MedDefense.

With centralized SSO, Keycloak acts as the central Identity Provider for connected applications.

When an employee leaves:

1. The administrator disables the employee's Keycloak account.
2. The employee can no longer obtain new SAML authentication responses from Keycloak.
3. Connected applications reject new authentication attempts from that account.
4. Administrators revoke existing application sessions and review any remaining local accounts or credentials.

This simplifies off-boarding and reduces the risk of former employees retaining access to organizational systems.

However, centralized SSO only provides this benefit when all relevant applications use the central Identity Provider and their existing sessions and local access paths are properly managed.

**Conclusion**

The MedDefense SAML configuration demonstrates how Keycloak can centralize authentication, provide user identity information and transfer role attributes to connected applications.

It also introduces important security controls, including session timeouts, brute-force protection, assertion expiration, audience validation and digital signatures.

Implementing centralized identity management can reduce the risk of unauthorized access caused by forgotten accounts and inconsistent off-boarding processes.
