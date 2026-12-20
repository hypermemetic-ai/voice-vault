# VoiceVault readiness

## Source and contracts

Start with the [README](../README.md) for product behavior and the API. The [capability specs](../openspec/specs/) describe the current contracts.

- [Recording storage](../openspec/specs/recording-audio-storage/spec.md) covers durable intake, staging and archival. Follow [the server](../src/server.mjs) and [SQLite storage](../src/db.mjs) through the [staging](../test/staging-server.test.mjs) and [recovery](../test/recording-recovery-server.test.mjs) tests.
- [Long recordings](../openspec/specs/long-recording-transcription/spec.md) pass through [voice activity detection](../src/vad.mjs), [WAV processing](../src/wav.mjs), [chunking](../src/chunker.mjs) and [transcription](../src/transcriber.mjs). The transcriber imports the qq-dictation recognizer by absolute path. Check that import before running the tests on a new host.
- [Bounded transcription and insertion](../openspec/specs/bounded-transcription-and-insertion/spec.md) covers backend failure and stale insertion. See [PendingDictation](../android/src/ai/hypermemetic/voicevault/PendingDictation.java) and [FloatingStatus](../android/src/ai/hypermemetic/voicevault/FloatingStatus.java) in the [Android app](../android/). The [native Paseo fixtures](../test/native-paseo/) cover a separate client integration.
- [Local speaker processing](../openspec/specs/local-speaker-boundary/spec.md) covers [speaker verification](../src/speaker.mjs), [profiles](../src/profile.mjs) and the [optional gate](../src/gate.mjs). Preserve the fallback when verification is unavailable. See the [gate](../test/gate.test.mjs) and [speaker](../test/speaker.test.mjs) tests for separate coverage.

## Offline checks

Use synthetic input, temporary storage and stub backends. From the repository root with Node.js 22 or later and a JDK that supports Java 11, run

```sh
VOICE_VAULT_SPEAKER_AUTODOWNLOAD=0 node --test \
  test/wav.test.mjs test/vad.test.mjs test/transcriber.test.mjs test/android-state.test.mjs
```

This checks WAV handling, speech detection, backend failures and Android state transitions. It leaves recording durability, API authentication, speaker calibration, device and clipboard behavior, and real latency unverified.

## Broader verification

See [Verification](../README.md#verification) for prerequisites. `npm test` runs the wider unit and integration suite. `npm run test:e2e` uses real backends and hardware. `npm run verify` runs [product verification](../scripts/verify-ticket.mjs), including signing and speaker benchmarks. Keep those checks and APK builds separate from documentation work.
