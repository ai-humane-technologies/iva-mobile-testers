# Brief: IVA mobile app, first walkthrough

Read AGENT_BRIEF.md first: its tools, rules and final report files all apply.
Only the mission changes.

About the app: IVA is a voice and video helper for field workers. This is an early
test build with only two screens: a sign-in screen and a "Signed in" screen.
Live voice and video are not built yet, so do not report their absence as a bug.

Rules for this run:
- Never try the real "Continue with Google" sign-in with any account, and never type a
  password or any personal data. If the Google picker opens, go back.
- Use the "Test sign-in (demo build)" button to reach the signed-in screen. It is local only.
- Check: layout at your persona's text size and screen, clipped or overlapping text,
  touch targets, contrast, dark or light status bar, the back button and app switching
  (leave and return to the app on each screen), rotation, offline behaviour (airplane
  mode, then tap Continue with Google and read the message), and wording a person
  like your persona would not understand.
- Sign out must return to the sign-in screen.

Report as AGENT_BRIEF.md says. Keep findings to what you saw on this device.
