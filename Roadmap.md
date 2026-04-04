# KrepAPI — Roadmap

---

## 1. `overrideVanilla` Key-Blocking Fix

**Problem:** `KrepapiKeyPipeline` constructs the consume list from the raw `defaultKey` GLFW integer received in `s2c_bindings`. If the player rebinds the key via Minecraft's controls screen, `overrideVanilla` continues to match against the original default key rather than the currently bound one.

**Fix:** Instead of caching the raw GLFW integer from the wire packet, the pipeline must read `KeyMapping.key` (`InputConstants.Key`) after registering the `KeyMapping` entries. The consume list in `KrepapiKeyPipeline` must be evaluated live against the current `KeyMapping` values on every key event — not once at `s2c_bindings` reception.

---

## 2. Paper Plugin 1.0.0 Release

**Problem:** The `paper-plugin` module is currently a reference implementation only — it logs `c2s_key_action` packets to the console and sends placeholder example bindings. It exposes no usable API for server developers.

**Goal:** A complete first release (`1.0.0`) delivering:

- A clean Java API for defining and sending bindings via a `KrepApiServer.defineBinding(...)` builder
- A Paper `Event` system for `c2s_key_action`: `KrepapiKeyActionEvent` carrying `Player`, `actionId`, `phase`, and `sequence`
- Removal of all `example-bindings` placeholder logic from the production JAR
- Javadoc coverage for all public API classes
- Published as a standalone `.jar` with the `:protocol` module shadowed in

---

## 3. Improved Custom Key System

**Problem:** Client-side custom keys currently require working directly at the `KrepApi.registerRawKeyListener` listener level. Server-side bindings offer no structured builder. Translation keys for `s2c_bindings` entries default to auto-generated `krepapi.server.<sanitized_actionId>` strings with no readable fallback in the controls screen.

**Goal:**

- Builder API for server bindings: `BindingDefinition.builder("mymod:sprint").defaultKey(GLFW.GLFW_KEY_V).displayName("Custom Sprint").overrideVanilla(true).category("mymod").build()`
- Client-side `KrepApi.registerLocalBinding(...)` for mod-owned bindings that function independently of a server handshake (no `s2c_bindings` required)
- Readable fallback display name when no matching `lang/` entry is present: render `displayName` from the wire packet directly in the controls screen

---

## 4. Persistent Key Saving

**Problem:** Server-sent `KeyMapping` entries (from `s2c_bindings`) are not persisted. Player remaps of those keys are lost on restart because Minecraft's `options.txt` only covers vanilla keybinds. Additionally, each incoming `s2c_bindings` packet recreates all entries from scratch, overwriting any existing player remaps.

**Goal:**

- A dedicated client-side configuration file `krepapi_bindings.json` (keyed per server address) storing persisted user remaps of server bindings
- On `s2c_bindings` reception: restore previously saved user remaps for known `actionId`s instead of overwriting them
- On controls screen key change: write the updated binding to `krepapi_bindings.json` immediately
- Client-side local bindings stored separately in `krepapi_local.json`

---

## 5. Minecraft 1.26.x Support

- Update Yarn mappings, Fabric Loom, and Fabric API to target 1.26.x
- Bump `KrepapiProtocolVersion.CURRENT` if field order or wire semantics change (per the versioning policy in `protocol.md`)
- Adjust `minModVersion` in `s2c_hello` accordingly
- Compile the Paper plugin against the 1.26.x Paper API; `Player.sendPluginMessage` compatibility is expected to be retained

---

## 6. Multi-Loader Support (NeoForge, Forge, Quilt)

**Problem:** The root module is exclusively `fabric-loom` with Yarn mappings. NeoForge uses `IPayloadType` and `neoforge.mods.toml`; Forge has its own networking stack; Quilt requires `quilt.mod.json`.

**Approach:**

- The `:protocol` module remains loader-agnostic (no Minecraft dependency) and is reused across all loaders without modification
- Architecture decision: **Architectury** as a shared abstraction layer, or separate subprojects (`:fabric`, `:neoforge`, `:forge`, `:quilt`)
- Shared logic (`KrepapiKeyPipeline`, `KrepApi` API surface, handshake flow) extracted into a `:common` module
- **Quilt:** `quilt.mod.json` + Quilt Standard Libraries (QSL) Networking API; existing Fabric mixin compatibility to be verified
- **NeoForge:** `neoforge.mods.toml`, `IPayloadType` + `IPayloadContext` replacing `CustomPayload`/`PacketByteBuf`
- **Forge (legacy):** Only if explicitly required; higher implementation effort due to divergent event bus and networking stack

---

## 7. Buffer Size Optimisation

**Problem:** `s2c_bindings` payloads containing many bindings with long `actionId` or `displayName` strings may exceed the vanilla custom payload size limit. The current implementation allocates buffers without pre-calculating the required capacity. Client-side use of `registerLarge` is documented as a note only and not enforced.

**Fix:**

- In `ProtocolMessages.encodeBindings`: calculate the byte size prior to buffer allocation by summing varint sizes and UTF-8 byte lengths of all string fields
- Automatically split `s2c_bindings` into chunks when the calculated size exceeds Fabric's payload limit; the client reassembles chunks using a `chunkIndex`/`totalChunks` header
- Bump `KrepapiProtocolVersion.CURRENT` when the chunking format is introduced
- Allocate `PacketByteBuf` with an `initialCapacity` derived from the pre-calculated size to avoid internal buffer copies

---

## 8. Server-Side Security Implementation for Developers

**Problem:** `c2s_key_action` packets are client-generated and entirely untrusted. The `paper-plugin` documentation advises rate-limiting and `actionId` validation, but neither measure is implemented. The `sequence` varint in `c2s_key_action` is not validated server-side.

**Implementation:**

- **Rate Limiter:** Token bucket per player; configurable `max-actions-per-second` in `config.yml` (recommended default: `20`); packets exceeding the limit are silently dropped with optional logging — no automatic kick
- **Sequence Validation:** The server tracks the last seen `sequence` value per player; any packet with `sequence ≤ lastSeen` is identified as a replay or flood attempt and discarded
- **`actionId` Whitelist:** The server validates every received `actionId` against the bindings most recently sent to that player via `s2c_bindings`; unknown IDs are discarded
- **API:** A `KrepapiSecurityPolicy` interface allowing developers to plug in custom validation logic (whitelist exceptions, per-binding rate limits, custom kick reasons)
- **Configuration (`config.yml`):**

| Key | Default | Description |
|---|---|---|
| `rate-limit.enabled` | `true` | Enable per-player rate limiting |
| `rate-limit.max-actions-per-second` | `20` | Token bucket refill rate per player |
| `rate-limit.burst` | `5` | Permitted burst above sustained rate |
| `sequence-validation` | `true` | Replay detection via `sequence` field |
| `actionid-whitelist` | `true` | Accept only previously sent `actionId`s |