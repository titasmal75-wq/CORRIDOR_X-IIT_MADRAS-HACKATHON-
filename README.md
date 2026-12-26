# CorridorX (Our idea solution for IIT Madras Road Safety Hackathon)

Design a polished, high-trust 4-screen mobile app prototype (iPhone 16 — 393×852) for "CorridorGuard" — a calm, preventive highway speed & safety companion for Indian National Highways (NH-27 Pilot Corridor).

Design System & Color Theory (60-30-10 Rule):
- Primary Canvas (60%): Warm Cream (#F8F5EE) and Soft Linen cards (#FFFDF9) with crisp 1px borders (#E6DFD1) — feels calm, daylight-readable, and civic-grade rather than harsh white or dark-mode sci-fi.
- Structural Brand Color (30%): Deep Forest Green (#1B4332) for headers, active states, navigation, and safe-zone indicators, paired with muted Sage Green (#D8E8DC) for subtle badges and pills.
- Semantic Accents (10%): Warm Terracotta Amber (#C86D2D) for Tier-1 gentle speed nudges and weather warnings; Muted Crimson (#B83A3A) strictly for Tier-3 urgent alerts / cloned plate warnings.
- Typography: Zero monospace or techy/coding fonts. Pair a refined, modern display serif or humanist font like "Plus Jakarta Sans" (bold, tight tracking) for large numbers/headings with "DM Sans" for clean, highly legible body text and UI labels. Use soft shadows (0 8px 24px rgba(27, 67, 50, 0.06)) and generous 20px–24px corner radii.

Create 4 Connected Screens for an Interactive Demo Flow:

Screen 1: Active Drive (Home — Compliant State)
- Top header: Greeting "CorridorGuard" with a clean leaf-shield icon, subtle status pill "NH-27 • Clear Weather" (Sage Green tint).
- Centerpiece Hero Card: Minimalist circular/arc speedometer gauge showing current average speed "86 km/h" inside a "100 km/h Corridor Limit" zone in Deep Forest Green.
- Route Progress Strip: Clean horizontal line showing "Node A (km 0) ———●——— Node B (km 10)" with subtle label "Privacy Mode: Auto-deleting compliant passes".
- Bottom Weather/Demo Control Bar (interactive): Pill switcher for demo purposes: "Clear (100)" | "Heavy Rain (80)" | "Dense Fog (60)".
- Bottom Navigation Bar: Drive | Alerts | Trips | Safety.

Screen 2: Dynamic Weather Shift & Tier-1 Gentle Nudge
- Triggered when "Dense Fog (60)" is selected.
- Top banner smoothly shifts to Warm Terracotta Amber tint: "Fog Detected Ahead — Corridor Limit lowered to 60 km/h".
- Hero Card turns warm cream-amber: Shows "74 km/h Avg" with a calm, non-distracting message: "Ease off by 14 km/h — No fine issued. VMS board ahead updated."
- Large, thumb-friendly secondary pill button: "Audio Chime Enabled" (icon) and a subtle button "Medical Emergency? Request Grace Window".

Screen 3: Evidence & Transparency Pass (Zero-Dispute Receipt)
- Header: "Corridor Pass Details" with a verified green shield "Tamper-Proof Verified".
- Side-by-Side Comparison Cards (clean rounded photo frames):
  - Left card: "Node A • km 0" — "2:22 PM"
  - Right card: "Node B • km 10" — "2:26 PM"
- Clean Math Breakdown card (no messy code boxes):
  - "Distance traveled: 10.0 km"
  - "Time elapsed: 4 min 41 sec"
  - "Calculated Average: 128 km/h"
- Vehicle Verification Pill: "WB-74-AB-1234 • Verified Sedan Match ✓" (or toggleable state showing a subtle warning "Mismatch Flagged — Under Review").
- Bottom Footer: "Cryptographically signed for dispute protection." + subtle "Download Proof PDF" button.

Screen 4: Hospital Emergency Grace Mode (Empathy Feature)
- Calm, reassuring Cream & Sage layout.
- Header: "Emergency Grace Active".
- Live Status Card: "Your corridor pass is paused from automated challans while routing to a registered hospital."
- Mini Map Card showing a clean cream-and-green route line to "Nearest Hospital • 4.2 km • 9 min ETA".
- Countdown pill: "Auto-verified upon hospital geo-fence arrival (18:40 remaining)".
- Bottom primary button in Deep Forest Green: "Confirm Safe Arrival".
