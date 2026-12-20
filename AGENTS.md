# VoiceVault

VoiceVault records, transcribes and recovers dictation locally. Read the [README](README.md) for product behavior and the [readiness guide](docs/native-readiness.md) for source locations, contracts and offline tests.

Save the original recording before transcription. Keep failed or interrupted recordings available for explicit retry. Recovery updates the same history item without copying, inserting or sending text. Preserve existing drafts and cancel pending insertion if the target changes.

Keep recordings, transcripts, voice profiles and databases private and local. Never send real data to development agents or cloud services. Use synthetic fixtures, temporary storage and stub backends for tests. Disable model downloads.

Preserve the Android signing identity and compatibility with existing server, desktop, AGY and Pi clients. Keep linked Android worktrees intact. For documentation work, leave the running system, phones and microphones alone. Skip APK builds, installs and live inference.
