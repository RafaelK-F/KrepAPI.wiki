# KrepAPI

KrepAPI is a Minecraft mod + server library that lets a **Paper server push custom key bindings to a Fabric client** and receive key-press events back — all over vanilla plugin-message channels (`krepapi:*`).

No custom proxy, no packet injection. If both sides speak the same protocol version the handshake completes automatically on join.

---

## How it works

```
Player joins
    └─► Paper sends s2c_hello  (protocolVersion, minModVersion, nonce)
            └─► Fabric replies  c2s_client_info (version, capabilities, nonce echo)
                    └─► Paper sends s2c_bindings  (actionId list + default keys)
                                └─► Fabric registers KeyMapping entries
                                        └─► On press → c2s_key_action (actionId, phase, seq)
```

The server never touches GLFW directly; the client never exposes raw input without a server opt-in. Both sides validate the nonce to prevent spoofing.

---

## Modules

| Module | Description |
|---|---|
| `protocol` | Shared wire-format codec (`ProtocolMessages`, `KrepapiChannels`). No Minecraft dependency — usable from any JVM project. |
| `fabric-mod` | Fabric 1.21.x client mod. Provides `KrepApi` listener API, raw-key pipeline, and `KeyMapping` injection from server bindings. |
| `paper-plugin` | Reference Paper 1.21.x plugin. Handles handshake, binding push, key-action logging, and optional client enforcement. |

---

## Quick start

### Server (Paper)

1. Drop `KrepAPI-Paper-*.jar` into `plugins/`.
2. Start the server — a default `config.yml` is generated.
3. Listen for key actions in your own plugin:

```java
// In your own Paper plugin, depend on KrepAPI-Paper
KrepapiEvents.KEY_ACTION.register((player, action) -> {
    if (action.actionId().equals("my_plugin:open_menu")) {
        // open your menu for the player
    }
});
```

4. Push bindings to a player after join:

```java
KrepapiFabricServerNetworking.sendBindings(player, List.of(
    new BindingEntry("my_plugin:open_menu", "Open Menu", GLFW.GLFW_KEY_M, false, "My Plugin")
));
```

### Client (Fabric)

Install the Fabric mod alongside your other mods. No configuration needed — the mod negotiates with the server on every join. Server-defined bindings appear under **Controls → KrepAPI / Server** and can be rebound by the player.

To intercept raw GLFW events independently of server bindings:

```java
KrepApi.registerRawKeyListener(event -> {
    if (event.key() == GLFW.GLFW_KEY_F5 && event.glfwAction() == GLFW.GLFW_PRESS) {
        return true; // consume — blocks vanilla perspective toggle
    }
    return false;
});
```

---

## Wiki pages

- **[[Protocol](https://github.com/RafaelK-F/KrepAPI/wiki/Protocol)]** — Wire format reference: channels, packet field tables, capability bits, kick reasons.
- **[[Client API](https://github.com/RafaelK-F/KrepAPI/wiki/Client-API)]** — Fabric-side API: raw key listeners, server binding registration, handshake flow, dedicated-server mode.
- **[[Paper Plugin](https://github.com/RafaelK-F/KrepAPI/wiki/Paper-Plugin)]** — Server-side setup: `config.yml` options, protocol-only usage, security notes.

---

## Security note

`c2s_key_action` is **untrusted input**. Always rate-limit incoming packets, validate `actionId` against what you sent in `s2c_bindings`, and never grant privileged actions based solely on key packets. See [[Paper Plugin → Security](https://claude.ai/chat/Paper-Plugin#security)](Paper-Plugin#security) for details.
```