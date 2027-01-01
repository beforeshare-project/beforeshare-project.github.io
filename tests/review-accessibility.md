# Keyboard review regression checklist

Serve the static app using `python3 -m http.server 8000 --directory dist`,
then visit `http://localhost:8000`. Use fictional data only.

1. In Protect text, enter `Emails demo@example.com and other@example.com. Code AB123456.`
   Run "Scan for sensitive data".
2. Inspect the detected-information checkboxes in the browser accessibility
   tree, or navigate with a screen reader. Their names should identify both
   the type and the visible match (for example, "Mask Email
   demo@example.com", "Mask Email other@example.com", and "Mask Possible
   identifier · review AB123456"). They should initially be checked.
3. Focus Deselect all and press Tab. Focus should move to the first
   match. Press Space. The first email should appear unmasked in Protected
   output while the second remains protected. Tab to the second match and
   toggle it with Space.
4. Activate Select all. Both email values must disappear from Protected
   output again; the checkbox state must be checked. The remaining mask
   behavior should not change.
5. Repeat at a narrow viewport. The browser should make no requests
   containing workspace content.

This makes existing visible match text available in each checkbox's name.
A screen reader may read the original sensitive value aloud: only use
fictional data in testing and consider your surroundings for real use.
