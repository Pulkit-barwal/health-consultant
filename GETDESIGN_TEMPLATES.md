# Average Athlete getdesign Templates

These template blocks are used as rapid style prompts for fast iteration before code edits.

## Template A: Home Dashboard (Glass, Data-First)
- Screen: iOS dashboard with no tab bar and no onboarding carousel.
- Layout order: header, recovery hero, two compact tiles, AI suggestion card, trend block, fixed bottom chat input.
- Visual: dark atmospheric background; glass only for tile/input containment.
- Hierarchy: recovery is largest element; secondary labels are compact uppercase.
- Accent: restrained warm orange for status and CTA.
- Constraints: no gamification, no decorative motion, no visual clutter.

## Template B: Suggestion Card (Apply / Ignore)
- Purpose: one actionable recommendation based on recovery metrics.
- Content: short diagnosis, one clear adjustment, confidence cue.
- Actions: primary `Apply`, secondary `Ignore`.
- Glass rules: card surface is glass, buttons use native glass styles where available.
- Tone: calm, precise, non-hype.

## Template C: Chat Input Bar
- Position: fixed at bottom, always visible.
- Structure: sparkles icon, editable text field, send action button.
- Behavior: text entry should feel system-native and resilient.
- Implementation note: use SwiftUIX `CocoaTextField` when default `TextField` is limiting.
