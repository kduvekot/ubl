# Branch status: superseded first attempt, kept for reference

*Written 2026-12-02.* **Not for merging.**

- **Made by:** the Claude session "Art and artpdf directories"
  (`session_01KP6YaYAnd1XNTc5N3aGr1m`), 9–10 September 2026. The branch was made
  from `ubl-2.5-python`, so it shares no history with `ubl-2.6`.
- **What is here:** three commits that add newly drawn, flat greyscale SVG icons
  (supplier, buyer, their B variants, forwarder, document, goods, parcel) and the
  four Fulfilment figures (`UBL-2.2-Fulfilment-1simple` … `-4consolidated`), all in
  `images/`. The session's later isometric icons and dock scene were never committed.
- **Why it is superseded:** the figures were rebuilt in
  [`kduvekot/ubl-work-on-svg-images`](https://github.com/kduvekot/ubl-work-on-svg-images)
  (from 30 September 2026) as a faithful reconstruction from their source, Tim
  McGrath's deck "ShipmentConsignment-2.ppt" (2012). The rebuild uses the deck's
  clip art, which the UBL editor approved for publishing on 2026-10-06 (question A4
  in that repository's README), with a newly drawn EPAL pallet in place of the
  watermarked stock photo. The figures are now draw.io drawings in
  [`oasis-tcs/ubl`](https://github.com/oasis-tcs/ubl), branch `ubl-2.6`:
  `images/UBL-2.2-Fulfilment-*.drawio`, with their pictures in
  `utilities/artwork/parts/`. No file from this branch was reused.
- **What carried over:** the source deck, the finding of the Dreamstime watermark,
  the EPAL pallet's dimensions (1200 × 800 × 144 mm), and greyscale only.
- **Findings raised here for the TC:** the watermarks in published UBL standards,
  the credit at `UBL.xml:842` (DES vs Port Community Systems), and where the CPFR
  figures came from. Whether these were raised with the TC has not been checked.
