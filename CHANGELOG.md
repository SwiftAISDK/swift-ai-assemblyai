# Changelog

## 1.3.1

- Align AssemblyAI requests with @ai-sdk/assemblyai 3.0.88. Document how to pass base64-encoded recordings through the native Data API, and verify the published MP3 fixture uploads as binary with the exact wire bytes. The owning AssemblyAI suite passed 63 offline tests. Reviewed npm @ai-sdk/assemblyai 3.0.85 to 3.0.88. Offline validation passed with 56 owning packages, 3839 reported owning tests, 1761 compatibility tests and 55 tooling tests. The source audit records matching-release changes and retained coverage gaps. Paid provider calls were skipped.
  Compatibility: Existing Data-based transcription and speech selectors remain source compatible. The request carries the current npm user-agent suffix.
