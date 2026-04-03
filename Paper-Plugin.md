<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Paper / Spigot integration</h1>
<h2>Reference plugin</h2>
<p>The <a href="https://github.com/RafaelK-F/KrepAPI/blob/main/paper-plugin"><code>paper-plugin</code></a> module is a minimal Paper plugin that:</p>
<ul>
<li>Registers plugin message channels (<code>krepapi:*</code>).</li>
<li>On join, sends <code>s2c_hello</code> and optionally waits for <code>c2s_client_info</code>.</li>
<li>Kicks players who miss the handshake when <code>require-krepapi: true</code> in <code>config.yml</code>.</li>
<li>After a short delay, sends example <code>s2c_bindings</code> (configurable).</li>
<li>Logs <code>c2s_key_action</code> payloads to the console.</li>
</ul>
<p>Build:</p>
<pre><code>./gradlew :paper-plugin:jar
</code></pre>
<p>Install the resulting <code>KrepAPI-Paper-*.jar</code> on Paper 1.21.x. Match the Minecraft protocol version to your clients (same major.minor as the Fabric mod).</p>
<h2>Using only the protocol JAR</h2>
<p>Other plugins can depend on the <code>:protocol</code> Gradle project (or copy the <code>net.shik.krepapi.protocol</code> package) and call <code>ProtocolMessages.encode*</code> / <code>decode*</code> with the same channel strings as in <a href="https://github.com/RafaelK-F/KrepAPI/blob/main/protocol/src/main/java/net/shik/krepapi/protocol/KrepapiChannels.java"><code>KrepapiChannels</code></a>.</p>
<h2>Configuration (<code>config.yml</code>)</h2>

Key | Default | Description
-- | -- | --
require-krepapi | true | Kick after handshake-timeout-ticks if no valid c2s_client_info.
minimum-mod-version | 1.0 | Lexicographic compare to client modVersion.
handshake-timeout-ticks | 200 | Timeout (20 ticks = 1 s).
send-hello-on-join | true | Send s2c_hello on join.
example-bindings | true | Push a sample binding after join.


<h2>Security</h2>
<p>Treat <code>c2s_key_action</code> as untrusted: rate-limit, validate <code>actionId</code> against what you sent in <code>s2c_bindings</code>, and never grant privileged actions solely on key packets.</p></body></html><!--EndFragment-->
</body>
</html># Paper / Spigot integration

## Reference plugin

The [`[paper-plugin](https://github.com/RafaelK-F/KrepAPI/blob/main/paper-plugin)`](https://github.com/RafaelK-F/KrepAPI/blob/main/paper-plugin) module is a minimal Paper plugin that:

* Registers plugin message channels (`krepapi:*`).
* On join, sends `s2c_hello` and optionally waits for `c2s_client_info`.
* Kicks players who miss the handshake when `require-krepapi: true` in `config.yml`.
* After a short delay, sends example `s2c_bindings` (configurable).
* Logs `c2s_key_action` payloads to the console.

Build:

```
./gradlew :paper-plugin:jar
```

Install the resulting `KrepAPI-Paper-*.jar` on Paper 1.21.x. Match the Minecraft protocol version to your clients (same major.minor as the Fabric mod).

## Using only the protocol JAR

Other plugins can depend on the `:protocol` Gradle project (or copy the `net.shik.krepapi.protocol` package) and call `ProtocolMessages.encode*` / `decode*` with the same channel strings as in [`[KrepapiChannels](https://github.com/RafaelK-F/KrepAPI/blob/main/protocol/src/main/java/net/shik/krepapi/protocol/KrepapiChannels.java)`](https://github.com/RafaelK-F/KrepAPI/blob/main/protocol/src/main/java/net/shik/krepapi/protocol/KrepapiChannels.java).

## Configuration (`config.yml`)

| Key | Default | Description |
| --- | --- | --- |
| `require-krepapi` | `true` | Kick after `handshake-timeout-ticks` if no valid `c2s_client_info`. |
| `minimum-mod-version` | `1.0` | Lexicographic compare to client `modVersion`. |
| `handshake-timeout-ticks` | `200` | Timeout (20 ticks = 1 s). |
| `send-hello-on-join` | `true` | Send `s2c_hello` on join. |
| `example-bindings` | `true` | Push a sample binding after join. |

## Security

Treat `c2s_key_action` as untrusted: rate-limit, validate `actionId` against what you sent in `s2c_bindings`, and never grant privileged actions solely on key packets.