# Campaign recipients: segment or filter, and "Don't send to"

**When to read:** the user asks to set or change a campaign's recipients, to send it
"to a segment", "to a filter" or "to those who …", or to keep a segment out of it: "don't send to",
"exclude", "skip", "everyone except".
**Return:** to the user with the write result; the live launch stays in the UI.

The "exclude inactive/new" toggles are UI only.

## Workflow

1. `campaign_get`. If the editability line says the campaign is not edited from here or is working, or its
   `state` is scheduled or already sending, do not change the recipients either: such a campaign is
   managed in the editor (the prohibition is in the "`campaign_edit`, `campaign_edit_content`,
   `campaign_create`" section of `SKILL.md`). Remember the current recipients from the `Recipients`
   block, and the excluded segments from its `recipientsExcludedSegments` line (no line — none).
2. Choose the method by the request:
   - **An existing segment by name** → `segments_list`. Several candidates or nothing —
     show what was found by name and let the user choose; do not ask the person for an id.
   - **The audience is described by conditions, or a segment plus conditions** → the filter-building skill (`maestra:filter-build`)
     with `root: User`, `filterablePropertySet: Default` and `includeFilterJson: true`. The result
     is usable only with `status: ready` and `platform: accepted`. If the filter-building skill is not in your skill listing, do not compose
     the filter yourself: say that recipients by conditions are unavailable and offer a segment.
   - **Keep whole segments out** ("don't send to «Recent buyers»", "everyone in «Subscribers» except
     «Staff»") → "Don't send to" below. A segment to exclude goes there, not into a filter, unless the
     user asks for a filter.
3. Confirmation before the write is always separate, even with an explicit request. Name
   the campaign, the method and the audience in words — the segment name or the filter conditions — and
   when the segment or filter changes, say that the previous recipients, if any, will be replaced. A change of
   "Don't send to" alone keeps the recipients: name the whole list after the change instead.
4. `campaign_edit`, then check the `Recipients` block of the response and say that launching the campaign is done in the UI.
   A version conflict — per the version-conflict item of the "Campaign version chain" in `SKILL.md`, without an
   automatic retry.

## "Don't send to"

The campaign's Recipients block has a "Don't send to" field: customers in these segments do not get the
campaign, even when the segment, filter or file it is sent to includes them. It works with all three kinds of
recipients and stays when the recipients change.

- Only a bulk campaign (`Manual`) in email, SMS, mobile push or a universal channel. Not in an automated
  campaign, web push or Viber: say so and stop.
- Up to 10 segments. Each one is a `segments_list` row with `entityType: User`, the user picks by name;
  pass `recipientsExcludedSegments` as `[{"segmentationInternalId":"…","segmentInternalId":"…"}]`, both
  values from the same row.
- The parameter replaces the whole list. To add a segment, pass the segments from step 1 plus the new one;
  to remove one, pass the others; `[]` clears the list.
- Do not put the segment the campaign is sent to into the list: the platform saves it, but the campaign is then
  not ready to send.
- The exclusion uses the segment's last finished calculation. A segment that has never been calculated stops
  the send: the campaign stays `readyForSending: no`. Where the platform names the reason, the save errors name the
  segment (`Segment "…" from "Don't send to" isn't calculated yet …`): relay it in words and offer to wait for the
  calculation or to remove the segment from the list. After the segment is calculated, the next save of the
  campaign checks it again. Where `readyForSending: no` comes with no named error, say the campaign is not ready
  and that a segment in "Don't send to" without a calculation is a possible cause, not a confirmed one.
- A segment used in "Don't send to" cannot be deleted while a campaign uses it.
