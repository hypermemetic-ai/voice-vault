# bounded-transcription-and-insertion

## Purpose
Avoid wedged backends and stale Android insertion without claiming real-device latency.

## Authority and evidence
This is a current implemented/accepted baseline, not a proposal or full live
certification. It governs this capability as it evolves; linked contracts retain
exact supporting detail. Planned work and coverage limits remain outside the
baseline in [native readiness](native-readiness.md).

Evidence (paths relative to repository root): `src/transcriber.mjs`, `test/transcriber.test.mjs`, `android/src/ai/hypermemetic/voicevault/PendingDictation.java`, `android/src/ai/hypermemetic/voicevault/FloatingStatus.java`, `test/android-state.test.mjs`.

## Requirements

### Requirement: Bounded cascade
Transcription SHALL try warm daemon then configured direct dGPU, iGPU and CPU tiers, reject malformed/non-200/ok:false daemon replies and bound daemon waits to at most 15 seconds. The cascade SHALL run per piece of a recording, so a piece that falls back does not repeat pieces that already succeeded. Every tier SHALL load the same configured model.

#### Scenario: Daemon rejects
- **WHEN** a stub daemon returns an error or fails to answer within its bound
- **THEN** transcription falls through to the next configured tier rather than hanging

#### Scenario: One piece falls back
- **WHEN** the stub daemon fails only for the second of three pieces
- **THEN** only that piece is sent to the next tier, and the transcript contains all three pieces in order

#### Scenario: Direct tiers use the configured model
- **WHEN** the configured model is `bark-3.0-clean-Q8_0`
- **THEN** a direct `handy` tier is invoked with `--model bark-3.0-clean-Q8_0`, not `turbo`

### Requirement: Explicit terminal failure
All-backend failure SHALL return failure/attempt evidence rather than success with an invented empty transcript; hung direct processes SHALL have a timeout.

#### Scenario: Every tier fails
- **WHEN** all stub backends reject the request
- **THEN** the caller receives terminal failure with attempt history

### Requirement: Fresh insertion ownership
Android pending insertion SHALL consume only a fresh recording once, and SHALL clear on failure/cancel or target app/window change so late output cannot satisfy a newer request.

#### Scenario: Context changes before completion
- **WHEN** a transcription finishes after its target context was replaced
- **THEN** the stale result is not inserted into the new context

### Requirement: Daemon audio length bound
The warm ASR daemon SHALL refuse WAV input longer than a configured bound (default 120 s) with an explicit error before passing it to the model, so an oversized request cannot crash the model process.

#### Scenario: Oversized request
- **WHEN** the daemon receives a request for a 10-minute WAV
- **THEN** it answers with an error naming the length bound, and its model process keeps running

### Requirement: Whole recording reaches the model
When a recording contains detected speech, transcription SHALL send the whole converted recording to the model, not a trimmed span. A recording with no detected speech, including after the low-frequency rescue, SHALL still return no speech without calling the model.

#### Scenario: Silence around speech
- **WHEN** a synthetic recording has 4 s of silence, 3 s of speech-like sound and 4 s of silence
- **THEN** the stub transcriber receives audio as long as the whole 11 s recording

#### Scenario: No speech
- **WHEN** a synthetic recording is silent throughout
- **THEN** the result reports no speech and the stub transcriber is not called

### Requirement: Android processing has a terminal deadline
Android SHALL terminate processing within a ten-minute client budget, cancel the upload, and clear pending insertion. A late response SHALL NOT copy text or alter a newer recording. Timeout/failure SHALL leave the original local recording available and permit a new recording.

#### Scenario: Server never finishes
- **WHEN** an upload or transcription response exceeds the processing budget
- **THEN** Android reports timeout, leaves processing, and accepts a new recording without waiting for the old network worker

### Requirement: Android reports explicit upload failures
Android SHALL distinguish invalid recording, connection/timeout, HTTP rejection, and invalid response from successful transcription. It SHALL release HTTP streams/connections and SHALL NOT expose audio, transcripts, recording paths or response bodies in failure feedback/logs.

#### Scenario: Error response
- **WHEN** the server returns non-200, ok:false, or a malformed success payload
- **THEN** Android reports failure and clears pending insertion without copying text

### Requirement: Ordinary composer events preserve fresh ownership
Automatic scrolling and keyboard/system overlay events SHALL preserve a pending insertion/send when the same target app/window and native composer remain valid. Actual target replacement or manual draft changes SHALL cancel automation.

#### Scenario: Composer scrolls after insertion
- **WHEN** the inserted text echoes and the same composer scrolls or resizes
- **THEN** the request remains eligible for one validated send

### Requirement: Refreshed draft is authoritative
Once Android reports the exact inserted draft from a refreshed native editor, an older cached tree snapshot SHALL NOT be treated as a manual edit or clear. The flow SHALL use refreshed identity, text and geometry before activation.

#### Scenario: Tree still contains the previous draft
- **WHEN** a refreshed composer contains the inserted text but Android child enumeration still returns the previous text
- **THEN** the older snapshot does not cancel the send and the uniquely validated action remains eligible

### Requirement: Semantic activation without duplicate fallback
Android SHALL prefer ACTION_CLICK on the validated primary action. Only rejected
activation SHALL permit a native tap of that same freshly validated control.
Accepted activation SHALL NOT be retried. Unchanged draft through the separate
confirmation deadline SHALL produce unconfirmed-send feedback.

#### Scenario: Native action invokes React Native handler
- **WHEN** ACTION_CLICK is accepted and the mock handler resets the expected draft
- **THEN** local submission is confirmed and no touch fallback occurs

#### Scenario: Accepted action is ineffective
- **WHEN** an accepted action leaves the expected draft unchanged
- **THEN** automation reports unconfirmed send without another activation

#### Scenario: Rejected action
- **WHEN** Android rejects ACTION_CLICK before activation
- **THEN** one gesture may activate the validated live control

### Requirement: Independent echo and Send readiness
Android SHALL bound insertion echo separately from Send readiness. It SHALL start
the five-second readiness allowance once at the first exact echo, reread live
state on events or bounded polling, and activate a ready Send immediately without
a minimum wait. It SHALL NOT activate Stop or extend readiness on repeated events.

#### Scenario: Delayed Stop-to-Send transition
- **WHEN** Stop becomes an enabled Send three seconds after confirmed insertion
- **THEN** fresh semantics permit one immediate submission

#### Scenario: Stale cached Stop or disabled state
- **WHEN** discovery returns a cached snapshot of a now-ready control
- **THEN** native refresh determines eligibility before any activation

#### Scenario: Send already ready
- **WHEN** exact insertion echo and an enabled Send are available immediately
- **THEN** no readiness timer delay precedes activation

### Requirement: Dictation appends to any app's composer
Android SHALL insert a completed dictation into the focused application's composer
by appending it to the existing draft, separated by one space, and SHALL NOT discard
the draft. A placeholder reported as editor text SHALL be treated as an empty draft.
Echo confirmation SHALL compare whitespace-normalized text.

#### Scenario: Draft already typed
- **WHEN** the composer contains "fix the bug" and the transcript is "and add a test"
- **THEN** the composer contains "fix the bug and add a test"

#### Scenario: Web echo whitespace differs
- **WHEN** the editor reports the written draft with a trailing paragraph break
- **THEN** insertion is confirmed

### Requirement: Composer submit for every app
Android SHALL use the same single-dispatch composer flow for every application. It
SHALL click only an enabled control inside the composer whose accessible name exactly
matches a submit name (including `Submit message`, `Queue message`, `Steer message`),
SHALL NOT dispatch IME enter or click controls matched by substring, and SHALL report
the confirmed outcome.

#### Scenario: Agent running in T3 Code
- **WHEN** the composer's control is named `Queue message`
- **THEN** it is clicked once and `Queued ✓` is shown after the composer clears

#### Scenario: Provider without text search
- **WHEN** accessibility text search returns no nodes and the submit control sits one level above a wrapper holding other controls
- **THEN** a bounded walk finds the control and the draft is sent once

### Requirement: Volume key holds
Volume key taps SHALL act on release and 500 ms holds SHALL act once while held,
replacing double presses. With Dictation Mode off, a Volume Up tap SHALL raise the
volume with the system slider and Volume Down SHALL pass through.

#### Scenario: Hold Volume Down in Dictation Mode
- **WHEN** Volume Down is held for 500 ms
- **THEN** auto-send toggles once and no insertion occurs

### Requirement: Silent feedback
Voice Vault SHALL NOT play sounds for recording, completion or mode changes.

#### Scenario: Start recording
- **WHEN** recording starts
- **THEN** only haptic and pill feedback occur
