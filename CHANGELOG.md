# AURA release notes

## 1.1.1 - A more reliable Auto-Mix (2026-12-11)

- Auto-Mix balances stems against each other using the genre's tonal balance; the music bus is no longer buried.
- Every stem judged on its average level; Apply is bounded (+3 / -8 dB per Apply, +6 dB total until Undo) and re-measured.
- No REF ticked by default (old row-1 REF removed once); same result at any buffer size or sample rate.
- Genre arrows (previous / next) next to the genre picker. Updated user guide.
- Download: https://github.com/Autonomous-Capital-Allocation-System/AURA-Updates/releases/tag/v1.1.1

## 1.1.0 - Redesigned interface (2026-11-15)

- Five views in a top bar: Mix, Fix list, Auto-Mix, Stems, Reference. Nothing removed; projects open unchanged.
- Mix home with the genre target corridor, Mix score, "Fix next" and Loudness / Stereo / Punch / Tonal balance cards.
- Fix list: ranked, Pin and "Not a problem for this track"; pins and hidden items are saved with the project.
- Mini mode (760x440) and a first-run screen. The Mac installer removes old AURA copies from the user plug-in folder.
- Download: https://github.com/Autonomous-Capital-Allocation-System/AURA-Updates/releases/tag/v1.1.0

## 1.0.0 - First full release (2026-10-18)

- Follows the 3.9.x betas; projects saved with a beta open unchanged.
- Code-signed installers (Windows Authenticode; macOS Developer ID + notarized).
- Updates that download and install from inside the plug-in (signed update notice).
- Free trial with no time limit; a license unlocks the actions that change your audio.
- Compact AURA Link sender window, more cloud AI providers, new user guide.
- Download: https://github.com/Autonomous-Capital-Allocation-System/AURA-Updates/releases/tag/v1.0.0

## 3.9.9 - Apply EQ from a card, clearer Apply Auto-Mix

- Frequency diagnostic cards now have a working "APPLY EQ" button: one click
  applies that card's gentle EQ move to the master AURA Assist EQ (turns Assist
  on; reversible with Flat). Shown only on cards that carry an EQ move.
- The Apply Auto-Mix button now explains why it is unavailable (enable
  Continuous, building the average, or all stems already on target) instead of
  just greying out. Apply Auto-Mix (level trims to your senders) and AURA
  Assist (master EQ) are separate, independent features.

## 3.9.8 - Two-column Auto-Mix, Reset Layout, AURA Assist

- Auto-Mix recommendations fill the tab as an even two-column grid, so every
  mapped stem is visible without scrolling. Click any row for its Peak/target/
  RMS detail.
- Reset Layout button in Settings restores the draggable panel sizes to default.
- AURA Assist (opt-in master Target EQ): turn on "Assist EQ (master)" and AURA
  applies a gentle corrective EQ to the master output. "Match to Target" nudges
  the 8 EQ bands toward the selected genre's target curve in one click, with a
  wet/dry mix and a Flat reset. OFF by default - AURA does not touch your audio
  unless you enable it, and it processes on the Master instance only.

## 3.9.7 - Resizable layout

- Two drag handles rebalance the main window. Drag the handle between the
  spectrum and the meters to shrink the Stereo/LUFS/Dynamics row and see more
  of the spectrum and Diagnostics cards. Drag the handle between the 8-band EQ
  row and the tabs to shrink the EQ tiles and see more of the Auto-Mix / stem
  list without scrolling.
- Both section sizes are saved with the project.

## 3.9.6 - Deep Field, Auto-Mix workflow, multi-provider AI

Deep Field:
- Opens on STEM FIELD; tabs are STEM FIELD, GENRE EQ GUIDE, WATERFALL.
- Genre EQ Guide text is readable at any window size, adds a whole-genre "ALL"
  overview as the first entry, and has an in-view genre picker whose change
  carries back to the main window and is saved with the project.

Auto-Mix:
- Recommendation rows are collapsible - every mapped stem fits without
  scrolling; click a row for its Peak/target/RMS detail.
- The peak-ceiling preset shows a clear RED active state; others are dimmed.
- TRUE Auto-Mix: "Apply Auto-Mix" sets every mapped sender's built-in AURA Trim
  to its recommendation in one move (from a stable Continuous read), so you hear
  the result immediately. Reversible with Undo. It adjusts AURA's own Trim, never
  a DAW fader; manual trimming still works.

Spectrum:
- The MIX / SIDE / TARGET and per-stem legend is a horizontal strip at the top,
  so it no longer collides with the high-frequency curve.

Settings - multi-provider AI:
- Choose a provider (Anthropic, OpenAI, Groq, OpenRouter, Together AI, Ollama,
  LM Studio, or a Custom OpenAI-compatible endpoint), a model, the endpoint and
  an API key, and press Test Connection to confirm it. API keys are stored on
  this machine only, never in your project file.

## 3.9.5 — workflow beta

Compact sender window:
- An AURA Link sender (any "Send as" instance) now opens as a small window with
  only the controls a sender needs: its mode, its Link Group, and the measured
  AURA Trim. Ten senders no longer take over the arrange page.
- Expand restores the full UI for routing help; senders reopen compact, and a
  Master instance is always full size.

Measurement no longer stalls on large buffers:
- The Auto-Mix "Measuring" gate now counts audio time (about 1.5 s) instead of
  analysis ticks, so a stem on a large DAW buffer reaches a recommendation
  instead of sitting on "Measuring" indefinitely. The row shows a live percent.

Includes everything in 3.9.4 (recommendation coherence, HEADROOM vs CLIPPING,
REFERENCE SET, Genre EQ Guide fixes).

## 3.9.4 — recommendation coherence beta

Auto-Mix decision coherence (fixes the contradiction seen in the v3.9.3 Ableton
test, where a Bass row read "Level is on target" beside a 6.6 dB target error):
- Balance and headroom corrections are combined, never substituted. When balance
  asks for attenuation the more conservative of the two wins; a raise is limited
  by available peak headroom and vetoed when the peak is already over the
  ceiling; the +/-12 dB display cap is applied last.
- Every row states what drove it (balance, peak ceiling, both, REFERENCE SET,
  measuring, stale, silent). Action text, badge and evidence always describe the
  same decision. A headroom-limited raise too small to act on reads "Hold (no
  safe raise)", never "on target".
- Continuous smoothing never blends passes that were decided differently or in
  opposite directions.
- HEADROOM vs CLIPPING: the -6/-3/-1 dBFS presets are peak ceilings and show an
  amber HEADROOM badge; red CLIPPING is reserved for a sample peak at or above
  0 dBFS. Header alert, Full Track report and rules cards use the same words.
- The REF row reads REFERENCE SET with the level it is held at; the genre figure
  is advisory only. AURA never normalizes the anchor.

Genre EQ Guide:
- All 40 profiles now receive a workflow line (21 previously fell through), the
  spectral-weighting branches are all reachable, INSTRUMENTS / DRUMS / BASS zone
  data was corrected, and clicking inside the zone plot no longer closes the guide.

Documentation:
- Built-in AURA Trim is the preferred level workflow; a Utility/Gain device before
  the sender is an optional alternative. Double-click wording is consistent.

## 3.9.3 — Kick measurement beta

- Separates Kick transient safety from musical-balance measurement: hit peak
  remains visible for headroom, while program RMS drives a percussive REF.
- Continuous and Full Track averaging includes the time between percussive
  hits, so sparse and frequent Kicks no longer appear equivalent.
- A hot but sub-zero Kick transient no longer freezes Bass, Vocal, or other
  tonal recommendations. A genuine digital over still blocks its own scope.
- Percussive REF rows expose program RMS, its target, and hit peak so the
  behavior can be verified directly in a DAW.

## 3.9.2 — diagnostic beta

- Adds a separate `Sender live - no signal` state, so a healthy sender carrying
  silence is not confused with a sender that stopped delivering audio frames.
- Includes all v3.9.1 identity, freshness, current-peak, telemetry, and
  double-click diagnostic changes.

## 3.9.1 — diagnostic beta

- Copied AURA Link instances can no longer remain live under the same sender
  identity; the later copy receives a distinct identity.
- Stem Mapping now shows each linked sender's audio age, frames drained in the
  latest analysis tick, and short identity for direct troubleshooting.
- Auto-Mix explicitly distinguishes stale sender audio, a missing REF, an
  unsafe REF, and active measurement instead of calling every state Listening.
- The long historical display peak no longer drives Auto-Mix clipping or gain
  safety decisions; current-window peak measurements are used instead.
- Double-click the Mix Score to open Deep Field, including Waterfall, Stem
  Field, and Genre EQ Guide.
- This is an evidence-gathering beta. Downstream nested-bus compensation has
  not been claimed or added; the telemetry is intended to prove that path first.

## 3.9.0

Nested routing and trustworthy level control:
- Every mapped node can name its immediate PARENT. Auto-Mix compares sibling
  nodes within that scope, never a summed bus against audio already inside it.
- Each scope can have its own REF. A hot or missing REF pauses only that scope;
  unrelated parent/child scopes remain independent.
- AURA Link senders have a built-in AURA Trim applied before both output and
  measurement. Leave the DAW fader at unity and use Trim so advice follows the
  exact signal change without an external Utility plug-in.
- Persistent sender IDs reconnect rows by identity rather than editable names,
  preserving parent and REF configuration across reloads.

Genre instrument EQ guidance:
- Double-click Mix Score and open GENRE EQ GUIDE in Deep Field.
- Select any mapped stem to see conservative instrument ranges and selected-
  genre context for cleanup, foundation, masking, character, presence and air.
- The guide is educational and contextual, not an automatic EQ recipe. AURA
  never applies EQ or changes DAW controls.

Release traceability:
- The header shows the exact build identifier next to the version.
- Windows and universal macOS installers are built only after unit tests and
  platform plug-in validation pass.

## 3.8.0

The stability and accuracy release: an independent external code audit was
verified finding-by-finding and fixed in one pass, plus everything from the
unreleased 3.7 (STEM FIELD, local AI) rolled in.

MIDI safety:
- MIDI output is now strictly manual and off by default. Arm the new MIDI
  toggle in the Auto-Mix tab (this opens the port), then click Send MIDI
  Now. No analysis mode - One-Shot, Continuous, or Full Track - ever moves
  DAW faders on its own (previously passive Continuous/Full Track passes
  transmitted CC moves every 4 seconds to a mapped port).
- Estimated (~) rows are never transmitted, and percussive sends now use
  the same peak metric the advice was computed from (drum CCs were ~10 dB
  off before).

AURA Link:
- Routing no longer needs a plugin window open: slot assignment, recovery
  and election all run in the audio engine, so restored projects route
  with editors closed, senders auto-recover when a slot frees, and a
  vanished sender can no longer wedge a stem on a headless master.
- Sender instances are now genuinely lightweight - no analysis, AI, or
  snapshot work while sending.

Accuracy:
- Whole-track and reference spectra average true power instead of dB
  (sparse content - hats, snare transients - no longer reads tens of dB
  low, which was biasing genre band advice toward "add more highs").
- Stem FFTs keep up at 88.2/96/192 kHz instead of silently analyzing
  spliced audio; every meter ballistic is sample-rate-normalized so
  44.1 kHz and 192 kHz sessions read identically.
- Full Track reports count analyzed AUDIO time, not wall-clock time -
  pausing the transport no longer dilutes passes, scores, or durations.
- Long-file analysis is much faster (integrated-loudness gating was
  re-scanning the whole file per hop; hour-long bounces were quadratic).
- Advice (rules and local AI) only fires on fresh, non-silent audio - no
  more EQ tips about audio that stopped playing, and no local-AI requests
  from an idle session.

Stability:
- Fixed a use-after-free when closing the editor as a reference finished
  loading, two data races (genre profile handoff, goniometer ring), a
  30 fps analysis loop left running after the host released resources,
  and a rare crash-on-close when an AI request was in flight (requests
  are now properly cancelled instead of the thread being force-killed).
- Settings and Report overlays are now truly modal: a full-window scrim
  blocks the background and Escape closes them.
- Project state restore is validated and bounded; only local/private-
  network Ollama endpoints are re-applied automatically from project files.
- macOS installer now actually removes legacy MixSenseAI copies on upgrade.

From the unreleased 3.7:
- STEM FIELD view (Deep Field): triple-click the Mix Score dial and switch
  to the STEM FIELD tab - a SPAN-style overlay of your mapped stems'
  smoothed spectra, color-matched to the main EQ. Click stem names to
  solo/combine, hover for a frequency + nearest-note readout.
- Local AI (optional): Settings exposes AI Mode + Ollama URL/model. Point
  AURA at a local Ollama model for Tier-1 diagnostics and the STUDIO
  assistant; nothing configured = the offline rules engine as before.
  Cloud stays off until secure key storage ships.
- Workflow: Auto-Mix is the first tab; a Check for Updates button sits in
  the main UI; the stem-mapping preset/auto-detect controls (which could
  overwrite careful manual mappings) were removed.

## 3.6.0

Pre-beta robustness pass - a four-front edge-case audit (Link lifecycle,
host/audio, UI abuse, file/data inputs) with the real breakers fixed.

Audio / host:
- NaN/Inf sanitized at the analysis boundary: one broken upstream block
  used to freeze LUFS, spectrum, and stem readings until reload.
- releaseResources() now parks the analysis thread before resetting, so a
  transport stop/unload can't race the gating-block vector (rare crash).
- FFT state resets on sample-rate change (was carrying stale-rate windows).
- Stem peak ballistics no longer scale with host buffer size; smoothed
  EMAs self-heal from a NaN.
- Offline bounces above ~10x realtime drop whole hops instead of splicing
  discontinuous windows; rendered audio was and remains bit-identical.
- Mono main-bus tracks are accepted (folded to both channels) instead of
  AURA hiding from the insert list.

AURA Link:
- A bypassed/frozen/deactivated master no longer holds the election
  forever - the heartbeat is gated on recent audio, so a live master
  takes over within ~3 s.
- Vanished or slot-reused senders mark their stem inactive immediately
  (generation + liveness checked on the drain thread), so Auto-Mix stops
  advising on stale or mis-identified audio - works with the editor closed.
- New senders flush buffered audio on assignment (no replay of old audio).
- All-10-slots-in-use shows an explicit notice instead of a false
  "SENDING"; duplicate same-type senders get distinct labels; a
  user-typed label is never clobbered by auto-fill.

UI / files:
- Fixed a use-after-free when a reference load completed as the editor
  closed; reference results delivered on the message thread.
- Reopening the editor during a Full-Track run no longer desyncs the
  toggle (which could silently restart and wipe the run).
- Unreadable/corrupt/empty dropped files show an explicit error; long
  offline analyses show status; dropping during analysis no longer kills
  a Full-Track run and does nothing.
- 64-bit file lengths (8-hour / high-SR files no longer truncate to
  garbage); mid-file read failures reported instead of analyzed as silence.
- editor_zoom = nan/inf in project state no longer collapses the window.
- UpdateChecker: bounded manifest read (no thread pinned by a stalled or
  10 MB response); prerelease versions sort below their final release;
  over-long release notes truncated.
- Header brand pulse dot actually animates; clip-threshold widgets stay in
  step when the host restores state with Settings open.

Known limitations (documented, not bugs): two projects open in one DAW
process share the Link registry (analyze one song at a time); analysis is
meaningless during an offline bounce.

## 3.5.0

The trust release - stem measurement rebuilt so what AURA shows matches
what your EQ and your ears say.

- Stem spectrum: 4096-point FFT per stem (was 1024 - at that resolution
  a 200 Hz high-pass had ~4 bins below the cut and window leakage drew
  phantom low-frequency energy). Curves now agree with Pro-Q/EQ Eight.
- Stem analysis is TRUE STEREO end to end: per-channel FFTs power-combined
  for the display, and levels measured as louder-channel peak + channel
  power RMS. The old mono fold cancelled side content, under-reading wide
  stems (vocals, big synths) by up to 10 dB - the primary source of
  "turn UP something already blasting" Auto-Mix advice. AURA Link now
  streams stereo; sidechain measurement fixed identically.
- Percussive recommendations use a ~2 s rec-peak (hold + 6 dB/s decay)
  instead of the 30 s display hold that pinned readings to the loudest
  hit of half a minute ago.
- Multi-solo: repeated S presses build a solo group on the spectrum
  (kick + sub + bass to hunt low-end clashes); SHOW ALL restores.
- Glass & Glow visual pass: vignette backdrop, gradient spectrum fill,
  circular Mix Score dial, sharper high-quality logo rendering, embedded
  brand typography (Space Grotesk), breathing status accents.
- Window: free corner-drag resizing (aspect-locked, 40-150%); +/- buttons
  still step presets; first launch opens at 75%.
- Cleanup: Send MIDI Now only appears when a MIDI port exists (with
  setup guidance otherwise); dead MaskingHeatmap component removed.

## 3.4.0

- **Balance mode**: mark a REF stem (typically the kick) and Auto-Mix
  advice becomes relative to it - the anchor is never moved and every
  other stem's target shifts to preserve your gain staging while matching
  the genre's balance. The Auto-Mix panel shows which mode is active.
- **10 stem slots** (up from 8): covers kick, snare, drum bus, sub, bass,
  vocals, instruments, FX, noise bed, and a spare. Slots 9-10 are AURA
  Link only (sidechain buses remain 8 for host compatibility).
- **Feather-light senders**: "Send as" instances skip all analysis (no
  FFT, LUFS, or oversampled true peak) - Relay-class CPU footprint.
- **Single-master election**: exactly one master instance consumes the
  link streams; additional master instances show a notice instead of
  silently competing for the audio (the cause of missing stem spectrum
  curves and unstable levels while setting up many instances).
- Recommendation rows show ANCHOR on the REF stem; new automated tests
  cover the link registry, master election, and balance math.

## 3.3.0

The flagship release: per-stem analysis that actually works everywhere.

- **AURA Link** - stems connect with zero routing, in every DAW. Keep AURA
  on the master bus, add AURA to each stem track, set its mode to
  "Send as: Kick" (Bass, Vocals, ...). The stem appears in the master
  instance instantly - named, typed, live-metered. Most DAWs expose only a
  single sidechain input to plug-ins, which made the old 8-input sidechain
  design nearly impossible to use; Link replaces it with direct
  instance-to-instance streaming inside the session (classic sidechains
  still work where supported and show an SC badge).
- Stem mapping overhaul: choosing a TYPE auto-fills the label (editable),
  rows show live fast-peak levels and LINK/SC badges, and the 30 Hz UI
  refresh no longer reverts dropdown selections mid-click.
- Recommendation transparency: every Auto-Mix row shows the measured level
  and the genre target it was compared against ("peak -6.2 dB > target
  -14 dB"); averaged passes show "Listening..." until a stem has played
  enough for a reliable read; estimates are labeled with a link hint.
- Spectrum comparison: new GENRE TARGET dashed guide (the per-band level
  the mix would sit at when matching the genre curve) and REF DELTA view
  (mix minus reference around a zero line, +/-18 dB).
- Windows text rendering fixed permanently (MSVC /utf-8): the garbled
  em dashes/bullets/ellipses that appeared throughout the interface since
  v1 are gone; remaining UI literals normalized.

## 3.2.0

Deep-audit release: the full codebase was reviewed against the documentation
and brought in line with it.

- Integrated LUFS now uses BS.1770-4 gating (400 ms blocks, -70 LUFS absolute
  and -10 LU relative gates); True Peak is genuinely 4x-oversampled per
  BS.1770-4 Annex 2, catching inter-sample peaks.
- Spectrum peak-hold works (it was pinned at 0 dBFS); analysis and display
  are correct at 48/88.2/96 kHz sessions.
- MIDI fader recommendations transmit correctly from Send MIDI Now and the
  Auto-Mix one-shot; the virtual port name is MixSense AI Control again, and
  the MIDI channel parameter is honored.
- Sidechain buses map to stems by bus (a disconnected sidechain no longer
  shifts later stems onto the wrong channels); mono sidechains supported.
- Deep Field Mode: Escape closes the overlay, the genre radar always includes
  the selected genre (top matches shown alongside), waterfall fills
  left-to-right without rescaling.
- Spectrum band tints add the documented cyan on-target state; the mix-score
  dynamics component uses the genre's crest-factor target.
- Drag and drop a bounced audio file anywhere on the window for a Full Track
  Report; offline results are no longer overwritten by live data.
- Vocal and FX stem types can now be auto-detected; genre switching, stem
  mapping, and AI settings are thread-safe.
- Fixed memory leaks in the Auto-Mix and report panels, several
  crash-on-close paths, and the Settings Apply wiping AI configuration.
- Genre data: seven genres' True Peak ceilings corrected to match the
  published table (hardstyle, ambient, lo-fi, jazz, classical, acoustic,
  film score).

## 3.1.0

- AURA is now published by ACAS Tools.
- Renamed the plug-in binary from MixSenseAI to AURA. Installers remove the
  old MixSenseAI copy so DAWs do not scan both.
- Replaced the automatic startup version check with a manual **Check Updates**
  button in Settings. AURA now contacts nothing until you click.
- Added a Windows setup installer (previously a batch-script install).

## 3.0.0 (beta)

- Live Mix Score — continuous 0-100 score from the stereo mix FFT.
- 40-genre profile library with LUFS targets, spectral curves, and
  gain-staging rules.
- Deep Field Mode — spectrogram waterfall + genre radar overlay.
- Pinned diagnostics cards.
- Full Track Report — offline file analysis without playback.
