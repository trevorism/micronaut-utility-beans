## 3.0.3

Depend on micronaut-security-utils 4.1.0: a token that reaches a new instance before auth's published key set has
loaded waits up to 5 seconds for it, off the event loop, instead of being refused with 401 after 1 second.

## 3.0.2

Depend on secure-http-utils 3.4.0: services fetch one app token per instance and client, shared by concurrent callers
and refreshed a minute before it expires, instead of one per concurrent request.
slf4j-api is pinned to the platform's 2.0.18 so compile and runtime classpaths match.

## 3.0.1

Align with Micronaut platform 5.2.11 and micronaut-security-utils 4.0.1: micronaut-security-annotations 5.4.4, the
platform's version.

## 3.0.0

Depend on micronaut-security-utils 4.0.0: services trust only auth's published key set, so tokens signed with the former shared
HS512 key are refused, and the verifier loads its keys at startup. `SecurityConstants.Config.SIGNING_KEY` is gone.

## 2.3.0

Depend on micronaut-security-utils 3.4.1: services verify tokens with secure-utils `TokenVerifier`, so RS256 tokens signed by a
key in auth's published key set are accepted alongside legacy HS512 tokens, and a `TokenVerifier` bean is available to inject.

## 2.2.0

Depend on micronaut-security-utils 3.3.0: routes that require `system` or `admin` refuse tokens that carry a tenant claim unless they set `@Secure(allowTenant = true)`.
Upgrade to Gradle 9.9.4, Micronaut 5.2.30 and Micronaut Security 5.5.4.

## 2.1.1

Update dependencies.

## 2.1.0

Update dependencies.

## 2.0.0

Upgrade dependency on micronaut security utils to version 3.0.0.

## 1.8.1
Bumped security-utils dependency
Upgrade dependencies -- micronaut is now at version 5.

## 1.7.2
Update dependencies including java to version 21

## 1.6.0
Update micronaut-security-utils dependency to latest

## 1.5.0
Update dependencies, now using latest secure utils and micronaut security utils

## 1.4.0 
Removed correlation provider. Updated dependencies.

## 1.3.0
Fix a bug with the `PassThruSecureHttpClient` when the auth header was missing.
Added bean name `passThruSecureHttpClient` in case another implementation of `SecureHttpClient` exists.

## 1.2.0
Update to Micronaut 4.2.0.
Allow unauthenticated requests to pass through the authenticated filter without an exception being thrown.

## 1.1.0
Allow injecting authentication from cookies

## 1.0.0
Upgrade micronaut utility beans to be compatible with Micronaut 4

## 0.1.0
Initial release
