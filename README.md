# Bankside Hub — website

*Fish smarter, blank less.* A stillwater fishing planner: is it worth going,
when is the best window, where on the water, at what depth, with what bait — and why.

Static site, no build step. Host the folder on GitHub Pages (or any static host).

- Weather: [Open-Meteo](https://open-meteo.com) — free, no API key. Modelled
  conditions, labelled as such; no severe-weather warnings.
- Scores: species-specific, next 7 days only. Water temperature leads;
  weights total 100%; gates are separate multipliers; 100 is reachable.
- Your venues, favourite waters, catches, PB records, slings, checklist and photo-weight reference are stored in your
  browser's localStorage only — nothing is uploaded. Use **Log → Export
  backup** to keep a copy or move to another phone.
- Add to Home Screen on iPhone/Android for an app-like launch.

Entered catch weights are exact and count towards personal bests. An optional
estimated range can be shown as a pill on the fish photo instead; estimates
never count as PBs. Set your net-ring or mat size once in Log as the photo
reference.

Sections: Today · Weigh (lb + oz) · Species · Guide · Clubs & waters · Log · PBs · Compare.

Log fish for Aaron (blue) or Arthur (orange) — the site is two-tone blue and
orange with neutrals only. Score bands run grey (under 25), washed
blue-grey (25–44), blue (45–64), teal (65–84), lighter orange (85–94)
and deeper orange (95+). Everyone / Aaron / Arthur columns filter the stats and
sessions, and each session splits into an Aaron half and an Arthur half.
Every session has a **Recap** button: a head-to-head for that session with
counts, species split, biggest fish, estimated totals, predicted score vs
what actually happened, conditions and the best photo, plus a **Share
recap** button that makes a PNG image of it — all from your own catches in
your browser. Ghost carp and F1 carp are their own log types. The PBs page is a
trophy wall plus species rows, updating itself from weighed fish merged with
PB-only records you add there (angler, species, exact weight lb/oz and/or
length cm, photos, optional venue/date/notes — editable and deletable, and
carried in the export/import backup). Catches and PB records can hold several photos — photos show whole and uncropped with blurred sides, little dots/arrows flick between them, and tapping a photo opens it full size. Biggest per person per species wins,
weight and length separately; estimates never count. All of it comes from
your own browser; nothing is seeded or shared.

Clubs & waters is a live nearby-waters search (OpenStreetMap, unverified)
plus your own Favourites — star a water or a saved venue to keep it there.
Nothing is hard-stored.

Compare puts two photographed fish side by side: pick both yourself, drop
matching numbered markers on the same mark, then call it Yes, Not sure or
No. There are no automatic suggestions; verdicts and markers are stored in
your browser and carried in the export/import backup, and a Yes links the
captures into a known-fish history.
