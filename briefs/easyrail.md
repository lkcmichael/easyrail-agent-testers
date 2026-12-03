# Mission: test EasyRail as a real new user

EasyRail (https://easyrail-tw.lin-micoll.workers.dev/) is a free web app that guides wheelchair users,
older passengers, travelers with large luggage and their caregivers through a transfer journey across
three metro operators in Taipei: Taoyuan Airport MRT (Airport Terminal 1, A12) → Taipei Metro
(Beimen G13, Zhongshan G14/R11, Hongshulin R27) → Danhai Light Rail (Hongshulin V01 → Tamsui
Fisherman's Wharf V26). No login. Four tabs at the top: Needs → Route overview → Guide → Transfers.
A globe button switches language (中文 / English / 日本語 / 한국어 / Indonesia); a gear button opens
Settings (text size, light/dark theme, in-station Bluetooth hints, version).

Known by design, do not report as bugs:
- Operator phone numbers live inside every Guide step card (the phone line under the step), not on
  the Transfers tab. The Transfers tab is a path summary only.
- Station names are shown as they appear on the signs (Chinese characters), with a translated name
  where one exists. Illustrations and photos are in Chinese because they are the station's own signage.
- On the Guide tab the four top tabs are collapsed into one icon button next to the globe.
- Settings labels are bilingual on purpose (for people who have not switched language yet).
- The "Main stops" count in Route overview counts the stations where you board, change or leave,
  not every station passed.

Only this demo corridor is covered. Other stations are out of scope: do not report that as a bug.
Elevator outage is a simulated scenario (a switch on the Needs screen), not live data.
Live train arrivals are real where shown; "updating" is the expected text when the source has no data.

Follow AGENT_BRIEF.md for tools, rules and the report format. In addition, for this site:

1. Start on the Needs screen: pick your persona's passenger type, keep the default origin and
   destination unless your goal says otherwise, press the main button to plan the route.
2. On Route overview, check that the total time, number of transfers and elevators are readable
   and that the segments (purple Taoyuan Metro, blue Taipei Metro, teal Danhai Light Rail) make sense.
3. On Guide, go through the steps with the next button. Each step should have an illustration,
   a short instruction, and sometimes a photo hotspot (camera icon) or live train card.
   Report any step where you would not know what to do next, any image that does not load,
   and any text in the wrong language.
4. On Transfers, check the elevator and gate information and the operator phone numbers.
5. Use your persona's language and settings from the start, and report every string that stays
   in Chinese or English when it should be translated, every cut-off label at large text size,
   and any contrast problem in dark mode.
6. Accessibility matters most here: unlabeled buttons, touch targets under 44 px, focus that is lost
   after pressing next, content that updates without warning. Report each kind once with screenshots.
