Welcome to the river-internet wiki!

The name River-Internet is tongue in cheek, the intent is actually to provide a secure version of River / Jini, over IPv6 networks.

# Goals (under development):
* TLSv1.2 by default, with support for the latest cyphers, including elliptic curve cryptography.
* Updated ConfidentialityStrength constraint for STRONG encryption.
* Atomic serialization, for services and clients, to fix security issues that would be present using standard java serialization.
* An additional default interface method added to net.jini.core.lookup.ServiceRegistrar, with this new method, lookup search results are returned as dynamic bootstrap proxy's provide interfaces to obtain Entry attributes, smart proxy, constraints and ServiceUI directly from distributed service providers after authentication.
* IPv6 Discovery
* Deprecation of existing ProxyTrust interfaces and classes, these are complex and don't protect against deserialization of unverified / unknown data, before trust (authentication) has been established over the connection, even worse, to establish the connection requires deserialization of unverified code and data.
* Smart proxy codebase jar files contain required permissions, the client can configure for a default set of permissions to grant to smart proxy's, the actual permissions granted will be the intersection of the sets of those required by the proxy and those the client allows, providing clients a way to limit proxy functionality for security reasons if necessary, while adhering to least privilege principles to limit security vulnerabilities.

# Atomic Serialization example:




