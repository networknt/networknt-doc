# IP Whitelist

The `ip-whitelist` middleware handler is designed to secure specific endpoints (e.g., health checks, metric endpoints, admin screens) by allowing access only from trusted IP addresses. This is often used for endpoints that cannot be easily secured via OAuth 2.0 or other standard authentication mechanisms, or as an additional layer of security.

It serves as a critical component in scenarios where services like Consul, Prometheus, or internal orchestration tools need access to technical endpoints without user-level authentication.

## Requirements

The handler supports:
*   **Per-Path Configuration:** Rules are defined for specific url path prefixes.
*   IPv4 rules use four octets. IPv6 rules require all eight groups. Write `0:0:0:0:0:0:0:1` for loopback because compressed forms such as `::1` are unsupported.
*   **Flexible matching:**
    *   **Exact match:** e.g., `127.0.0.1` or `FE45:00:00:000:0:AAA:FFFF:0045`
    *   **Wildcard match:** e.g., `10.10.*.*` or `FE45:00:00:000:0:AAA:FFFF:*`
    *   **CIDR Notation (Slash):** e.g., `127.0.0.48/30` or `FE45:00:00:000:0:AAA:FFFF:01F4/127`
*   **Default Policy:** Configurable default behavior (allow or deny) when no specific rule is matched.

## Configuration

The configuration is managed via `whitelist.yml`.

### Configuration Options

*   **`enabled`**: (boolean) Enable or disable the handler globally. Default `true`.
*   **`defaultAllow`**: (boolean) Determines the behavior for the IP addresses listed in the configuration.
    *   **`true` (Whitelist Mode - Most Common):** If `defaultAllow` is true, the IPs listed for a path are **ALLOWED**. Any IP accessing that path that is *not* in the list is **DENIED**. If a path is *not* defined in the config, access is **ALLOWED** globally for that path.
    *   **`false` (Blacklist Mode):** If `defaultAllow` is false, the IPs listed for a path are **DENIED**. Any IP accessing that path that is *not* in the list is **ALLOWED**. If a path is *not* defined in the config, access is **DENIED** globally for that path.
*   **`paths`** maps each path prefix to a non-empty list of IP patterns. An empty map applies `defaultAllow` to every request.

### Path matching by version

**Released versions 2.4.2 and 2.5.0** use a plain string prefix check. A rule for `/admin` also covers `/administrator`. The handler does not trim prefixes or guarantee their evaluation order. Avoid overlapping prefixes, including a catch-all `/` alongside more specific paths. Check for stray spaces and missing leading slashes yourself.

#### Unreleased changes

The following behavior applies to development builds of `2.x` and `master` that include the [prefix validation change](https://github.com/networknt/light-4j/issues/3018). Check your build before relying on it.

The first matching prefix wins for all HTTP methods. List specific prefixes before broader ones and put `/` last if you need a catch-all. Prefixes match whole path segments. For example, `/admin` covers `/admin` and `/admin/users` but leaves `/administrator` alone. A trailing slash matters. The prefix `/admin/` covers `/admin/users` but leaves `/admin` itself uncovered.

The handler trims surrounding whitespace, including non-breaking spaces, and warns when it skips a blank prefix. Each nonblank prefix must start with `/` and be unique after trimming and path normalization. For example, `" /admin"` and `"/admin"` conflict.

Use each key only once. The whitelist rejects repeated keys in a JSON string. For YAML mappings, the loader may keep only the last value before the whitelist sees the map. On `master`, set the JVM option `-Dlight-4j-yaml-allow-duplicate-keys=false` to reject duplicate YAML keys across the application. The `2.x` branch does not provide this option.

**Before upgrading**, check the address lists as well.

- Each configured path needs a non-empty list. IPv4 octets must be between 0 and 255. CIDR prefix lengths must be between 0 and 32 for IPv4 or 0 and 128 for IPv6.
- The handler clears host bits, so `192.0.2.7/24` now matches the entire `192.0.2.0/24` network. This can allow or block more clients depending on `defaultAllow`.
- To cover both address families, specify both `0.0.0.0/0` and `0:0:0:0:0:0:0:0/0`. With `defaultAllow: false`, the IPv4 rule alone leaves IPv6 clients allowed on that path.

An enabled whitelist rejects invalid rules at startup. If a reload rejects a rule while the whitelist is active, the current policy stays in effect. Disabling the whitelist clears that policy. Re-enabling it with invalid rules causes requests through the handler to fail until the configuration is corrected.

### Example `whitelist.yml` (Template)

```yaml
# IP Whitelist configuration

# Indicate if this handler is enabled or not.
enabled: ${whitelist.enabled:true}

# Default allowed or denied behavior.
defaultAllow: ${whitelist.defaultAllow:true}

# List of path prefixes and their access rules.
paths: ${whitelist.paths:}
```

### Configuring via `values.yml`

You can define the rules in `values.yml` using either YAML or JSON format.

#### YAML Format
Suitable for file-based configuration.

```yaml
whitelist.enabled: true
whitelist.defaultAllow: true
whitelist.paths:
  /health:
    - 127.0.0.1
    - 10.10.*.*
  /prometheus:
    - 192.168.1.5
    - 10.10.*.*
  /admin:
    - 127.0.0.1
```

#### JSON Format
Suitable for config servers or environment variables where a single string is required.

```yaml
whitelist.paths: '{"/health":["127.0.0.1","10.10.*.*"],"/prometheus":["192.168.1.5","10.10.*.*"],"/admin":["127.0.0.1"]}'
```

## Logic Flow

1.  **Extract IP:** The handler extracts the source IP address from the request.
2.  **Match Path:** The handler selects a prefix using the [matching rules for your version](#path-matching-by-version).
3.  **Find ACL:** If a matching path prefix is found, it retrieves the corresponding Access Control List containing rules (IP patterns).
4.  **Evaluate Rules:**
    *   It iterates through the rules for the IP version (IPv4/IPv6).
    *   If a rule matches the source IP:
        *   It returns `!rule.isDeny()`. (In `defaultAllow=true` mode, rules are allow rules, so `deny` is false, returning true).
    *   If no rule matches the source IP:
        *   It returns `!defaultAllow`. (In `defaultAllow=true` mode, if IP is not in the allow list, it returns false (deny)).
5.  **No Path Match:** If the request path is not configured:
    *   It returns `defaultAllow`. (In `defaultAllow=true` mode, unknown paths are open).

## Error Handling

If access is denied, the handler terminates the exchange and returns an error.

*   **Status Code:** 403 Forbidden
*   **Error Code:** `ERR10049`
*   **Message:** `INVALID_IP_FOR_PATH`
*   **Description:** `Peer IP %s is not in the whitelist for the endpoint %s`

## Usage

1.  Add the `ip-whitelist` module dependency to your `pom.xml`.
2.  Add `com.networknt.whitelist.WhitelistHandler` to your `handler.yml` chain.
3.  Configure `whitelist.yml` (or `values.yml`) with your specific IP rules.
