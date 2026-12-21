# Contract: weight sources and scale drivers

**Code**: `shared/…/scales` (drivers, simulated scale) and `androidApp/…/ble` (transport) |
**Research**: R5, R6, R20 | **Principles**: VII, VIII and X of the
[constitution](../../../.specify/memory/constitution.md)

Three layers, each replaceable without touching the others:

1. **Weight source**: what the brew engine sees. A Bluetooth scale today, the camera later.
2. **Driver**: turns one brand's bytes into events and commands into bytes.
3. **Transport**: carries bytes. Real Bluetooth on the phone, the simulated scale in tests.

A new brand is a new driver. A new way of reading the weight is a new weight source. Neither changes
the screens or the calculations.

## Weight source

```kotlin
interface WeightSource {
    val state: StateFlow<SourceState>      // SEARCHING, CONNECTING, READY, LOST, BLOCKED
    val capabilities: Capabilities
    val events: Flow<ScaleEvent>
    suspend fun send(command: ScaleCommand): CommandResult
}
```

**Events**

- `Weight`: milligrams, the decimals sent, and the moment it arrived.
- `Timer`: started, stopped or reset, and its value when the scale sends it.
- `Tared`: the scale was tared with its own button.
- `Battery`: percent.
- `UnitChanged`: grams or another unit.

**Commands**: `Tare`, `StartTimer`, `StopTimer`, `ResetTimer`.

**Result**: `Done`, `NotSupported` or `Failed`, with the reason. On `NotSupported` the engine does
the job itself, by subtracting the weight or keeping its own time, and the person was told before
the brew (FR-006).

**Capabilities**: whether it tares and controls the timer on command; whether it reports the timer,
its own buttons and the battery; its decimals and capacity; whether it goes silent while the weight
is stable; and the kind of source, Bluetooth or camera.

## Driver

```kotlin
interface ScaleDriver {
    val profile: ScaleProfile
    fun matches(advertisement: Advertisement): Boolean
    fun open(link: ScaleLink, clock: Clock, scope: CoroutineScope): WeightSource
}
```

- Decoding is a pure function from bytes to events, tested with recorded packets.
- A packet that is short, damaged or fails its checksum is dropped and counted. It never crashes the
  app and never becomes a weight (principle VII).
- A message split across notifications is put back together.
- What the protocol needs to stay alive, such as a heartbeat, belongs to the driver.
- **Sign of life**: any valid packet. A scale that goes silent while stable is asked something
  periodically by its driver, so silence always means trouble. With no sign of life for 1.5 s the
  source is `LOST`, and the person is told within 2 s (FR-005).
- The moment of arrival is stamped by the transport, as early as possible.

## Transport

```kotlin
interface ScaleTransport {
    fun search(): Flow<Advertisement>      // name, services, manufacturer data, platform id
    suspend fun connect(platformId: String): ScaleLink
}

interface ScaleLink {
    val state: StateFlow<LinkState>
    fun notifications(characteristic: Uuid): Flow<ByteArray>
    suspend fun write(characteristic: Uuid, bytes: ByteArray, withResponse: Boolean)
    suspend fun close()
}
```

- The platform id is the Bluetooth address on Android. It is used to reconnect and stays in the app's
  storage. It is never logged, exported or recorded.

## Profiles and the list of scales (FR-001, FR-002)

- One profile per protocol family: Acaia old, Acaia new, Bookoo, Timemore.
- A profile is `TESTED` or `EXPERIMENTAL`. Experimental ones are not listed in a search. With "Show
  experimental scales" on, they are listed, marked as experimental, and the app warns before
  connecting.
- A profile becomes `TESTED` only when, for a real scale of that family:
  - its recorded packets for stories 1 to 4 are in the repository as tests;
  - the owner or a tester confirmed those stories on the scale, in writing (SC-017).
- The person never has to say which scale they have: the search matches each advertisement against
  every listed profile.

## Where each protocol comes from

- `docs/protocol-sources.md` lists, for every message of every driver, its source: the
  manufacturer's document, permissively licensed code used as a description, or our own recording.
- No code is copied or translated from a GPL or AGPL project.

## Simulated scale (principle X)

- It implements `ScaleTransport`, so the whole app runs against it with no Bluetooth.
- **Replay**: it plays a recorded file with the original timing, on the simulated clock.
- **Generated**: steady, accelerating, pulsed and interrupted pours; lost packets; a dropped
  connection; a vessel removed; a bump; a scale that comes back at zero. Each driver has a test-only
  encoder for this. The encoder must reproduce the recorded packets byte for byte, so generated
  packets are as real as recorded ones.
- It answers commands as the real scale does, including refusing them.

## Recorded packets

A plain text file, one packet per line.

```text
# coffee-brew packets v1
# brand: … | family: … | model: … | firmware: …
# scenario: steady pour to 160 g
# recorded with: app 0.1.0, debug build
# address and device name removed
+0     rx <characteristic>  <bytes in hexadecimal>
+98    rx <characteristic>  <bytes in hexadecimal>
+1503  tx <characteristic>  <bytes in hexadecimal>
```

- Times are milliseconds since the first packet. No date or time of day.
- The recorder, in the debug build, removes the Bluetooth address and the device name before saving.
  The name often carries part of the address.
- A check in the repository's tests refuses any recording that contains an address pattern.
- Each new recording is read by a person before it is committed, because a protocol may carry a
  serial number inside a packet. The check tool lists the bytes that never change from packet to
  packet, where such a number would be, so that reading does not mean reading hexadecimal.

## Required tests

- For every driver: decoding of each recorded packet; damaged, short and split packets; commands
  encoded as recorded; a refused command; liveness lost in time.
- For every profile: the whole set of simulated pours of stories 1 to 4.
- Experimental profiles hidden by default, listed and marked with the setting on.
- Reconnection to the last scale, on opening and after a drop, keeping the time and the step.
- No address in any file under the recordings folder.
