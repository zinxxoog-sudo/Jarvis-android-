# JARVIS UI Design Requirements

## Visual direction
- Theme: Iron Man-inspired futuristic HUD ("iron" style).
- Primary accent: electric cyan on a deep black / graphite background.
- Main screen: holographic AI Core, centered and dominant.
- Keep the interface mobile-first, legible, and usable on Android phones.

## Main screen
- Central cyan holographic orb/core with layered concentric rings, subtle scan lines, and a soft glow.
- Small HUD panels around the core for connection state, time, and assistant status.
- Clear primary microphone / Tap to Speak control.
- Text input and chat history accessible without crowding the core.
- Secondary controls for mute, voice output, and settings.

## Assistant states
- IDLE: slow ambient pulse; label "JARVIS READY".
- LISTENING: brighter cyan pulse and live waveform; label "LISTENING".
- THINKING: rotating / scanning ring; label "PROCESSING".
- SPEAKING: rhythmic orb glow and audio waveform; label "SPEAKING".

## Interaction and accessibility
- Large touch targets and readable contrast.
- Show microphone permission / unavailable states clearly.
- Never show a fake listening state if microphone permission or speech recognition is unavailable.
- Provide a visible text alternative to voice input.
- Use Hindi and English labels / responses as appropriate.
- Animations should be lightweight and respect reduced-motion preferences where available.

## Implementation note
This file records the approved visual specification. The Android source currently lives inside `JARVIS_Phone_Build_Kit.zip`; the APK workflow extracts and builds that archive. The UI implementation must be applied to the source in that archive before a new APK can contain these changes.
