<html>
<body>
<!--StartFragment--><html><head></head><body><h1>KrepAPI</h1>
<p>Fabric client mod (Minecraft 1.21.x / Yarn) plus a shared binary protocol for <strong>server-driven key bindings</strong>, <strong>raw key events</strong> with optional <strong>vanilla blocking</strong>, and an optional <strong>handshake</strong> so Paper or Fabric dedicated servers can require the mod.</p>
<hr>
<h2>How it works</h2>
<pre><code>Player joins
    └─► Paper sends       s2c_hello        (protocolVersion, minModVersion, nonce)
            └─► Fabric replies             c2s_client_info  (version, capabilities, nonce echo)
                    └─► Paper sends        s2c_bindings     (actionId list + default keys)
                                └─► Fabric registers KeyMapping entries
                                        └─► On press → c2s_key_action (actionId, phase, seq)
</code></pre>
<p>The server never touches GLFW directly; the client never exposes raw input without a server opt-in.</p>
<hr>
<h2>Modules</h2>

Module | Role
-- | --
:protocol | Channel ids, varint/UTF helpers, ProtocolMessages encode/decode — no Minecraft dependency.
Root (fabric-loom) | Fabric client + common code: payloads, server networking, mixins, KrepApi.
:paper-plugin | Reference Paper plugin — plugin messages, handshake, config.yml.


<h2>Build</h2>
<pre><code>./gradlew build
./gradlew :paper-plugin:jar
</code></pre>
<hr>
<h2>Wiki pages</h2>
<ul>
<li><strong><a href="https://claude.ai/chat/Protocol">Protocol</a></strong> — Wire format reference: channels, packet field tables, capability bits, kick reasons.</li>
<li><strong><a href="https://claude.ai/chat/Client-API">Client API</a></strong> — Fabric-side API: raw key listeners, server binding registration, handshake flow, dedicated-server mode.</li>
<li><strong><a href="https://claude.ai/chat/Paper-Plugin">Paper Plugin</a></strong> — Server-side setup: <code>config.yml</code> options, protocol-only usage, security notes.</li>
</ul>
<hr>
<h2>Security note</h2>
<p><code>c2s_key_action</code> is <strong>untrusted input</strong>. Always rate-limit incoming packets, validate <code>actionId</code> against what you sent in <code>s2c_bindings</code>, and never grant privileged actions based solely on key packets. See <a href="https://claude.ai/chat/Paper-Plugin#security">Paper Plugin → Security</a> for details.</p></body></html><!--EndFragment-->
</body>
</html># KrepAPI

Fabric client mod (Minecraft 1.21.x / Yarn) plus a shared binary protocol for **server-driven key bindings**, **raw key events** with optional **vanilla blocking**, and an optional **handshake** so Paper or Fabric dedicated servers can require the mod.

---

## How it works

```
Player joins
    └─► Paper sends       s2c_hello        (protocolVersion, minModVersion, nonce)
            └─► Fabric replies             c2s_client_info  (version, capabilities, nonce echo)
                    └─► Paper sends        s2c_bindings     (actionId list + default keys)
                                └─► Fabric registers KeyMapping entries
                                        └─► On press → c2s_key_action (actionId, phase, seq)
```

The server never touches GLFW directly; the client never exposes raw input without a server opt-in.

---

## Modules

| Module | Role |
|---|---|
| `:protocol` | Channel ids, varint/UTF helpers, `ProtocolMessages` encode/decode — no Minecraft dependency. |
| Root (`fabric-loom`) | Fabric client + common code: payloads, server networking, mixins, `KrepApi`. |
| `:paper-plugin` | Reference Paper plugin — plugin messages, handshake, `config.yml`. |

## Build

```
./gradlew build
./gradlew :paper-plugin:jar
```

---

## Wiki pages

- **[[Protocol](https://claude.ai/chat/Protocol)](Protocol)** — Wire format reference: channels, packet field tables, capability bits, kick reasons.
- **[[Client API](https://claude.ai/chat/Client-API)](Client-API)** — Fabric-side API: raw key listeners, server binding registration, handshake flow, dedicated-server mode.
- **[[Paper Plugin](https://claude.ai/chat/Paper-Plugin)](Paper-Plugin)** — Server-side setup: `config.yml` options, protocol-only usage, security notes.

---

## Security note

`c2s_key_action` is **untrusted input**. Always rate-limit incoming packets, validate `actionId` against what you sent in `s2c_bindings`, and never grant privileged actions based solely on key packets. See [[Paper Plugin → Security](https://claude.ai/chat/Paper-Plugin#security)](Paper-Plugin#security) for details.