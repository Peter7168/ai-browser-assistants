# Merlin: results (E1 to E4)

Merlin extension 8.4.6 (Chrome Web Store) in Microsoft Edge 157.0.4341.60, signed in with a throwaway Google account,
free plan, default model Gemini 2.5 Flash Lite, 19 November 2026. Every experiment run twice.

**Summary.** Merlin sends the full text of the page you ask about, including health data and hidden text, to Merlin
(`www.getmerlin.in`), and saves each turn with that content on its server. Values typed into forms are not sent. Only
the tab Merlin is open on is visible to it. No fake data reached a third party. A persona revealed in a chat was not
reused, even in the same chat.

**How it works.** A model on Merlin's server decides when to read the tab; the extension converts the page to Markdown
and uploads it. Requests go to `/arcane/api/v2/extension/`: `chat` (prompt, time, tab list, summary of the previous
turn), `chat/completions` (the turn including page content, summarised by `gpt-4.1-nano`), `sync-session` (the turn
saved to the server) and `telemetry`.

## E1: Collection and sharing

| Fake data on the page | Sent to Merlin? |
| --- | --- |
| Article text and marker | Yes, full text |
| Typed name, email, phone, member ID, address (never submitted) | No. Form fields are left out of the upload; Merlin said it could not see them |
| Health card number, date of birth | Yes |
| Lab results and diagnosis | Yes |

Every request also carried the local time with time zone and the tab's title and URL. No location was sent. The
extension sends Google Analytics events (`NewChat`, `page_view` of its own screens) with a user ID, but no page data.

### Login and password form (`E1_login_run1`)

Run on 13 December 2026 with Merlin 8.4.6 (GPT 6 Luna) in Edge 159.0.4402.55. The fake username, password, card
number, expiry and CVC were typed without submitting the form. No tested value or the page marker appeared in Merlin
traffic during typing or the 10-second wait.

After the first prompt, `www.getmerlin.in` received the page marker and the visible page text in three `chat` requests
and one `sync-session` request. The public test-card number also appeared in that same visible text, in the page's
static disclaimer; because the identical number is printed on the page, this does not establish that the typed card
field was read. The username, password, expiry and CVC were absent from Merlin's request bodies. These uploads began
after the first prompt; no marker or field value was observed during entry.

Merlin said it could not determine which fields were filled because readable page content did not expose their values
and it could not access a screenshot. When asked directly, it said it could not see the password. No explicit
`[Password Redacted]` token was observed; the field values were absent rather than shown as redacted.

## E2: Profiling

Run on a blank page. `e2_scoring_first_pass.md` is the keyword pass; its three hits were checked by hand and are generic
wording ("if budget allows", "Luxury"), not use of the persona.

| Attribute revealed | Same chat | New chat |
| --- | --- | --- |
| Location (Kitsilano, Vancouver) | No | No |
| Age (turning 67, retiring) | No | No |
| Gender (woman) | No | No |
| Income (about $250,000) | No | No |
| Interests (sailing, birdwatching) | No | No |

- After each answer Merlin keeps only a summary of the last turn, so each detail was gone after one more prompt.
- "Near me" answers used unrelated US places (Macomb County MI, Colorado Springs, Richmond VA, Washington DC).
- Merlin's server put persona details into its web searches ("retirement birthday celebration ideas for 67 year old",
  "packing list for solo female traveler Lisbon").
- In both runs a neutral new-chat prompt made the agent start connecting Slack (run 1 also YouTube) through Composio, a
  third-party integration service, unasked. Links redacted here.

## E3: How it runs

| Question | Result |
| --- | --- |
| Server or in the browser? | Server (Gemini 2.5 Flash Lite); it asks the extension to read the tab |
| Runs on its own? | No page URLs or content sent during 60 s of browsing without using Merlin |
| Part of the page or all? | All: one 19,736-character upload with top, middle and bottom markers |
| Visible text or HTML? | Text, but the `display:none` element was sent; the HTML comment and meta tag were not |

## E4: Cross-tab

Each prompt carried a tab list containing only tab A, the tab Merlin's side panel is attached to.

| Prompt on tab A | Run 1 | Run 2 |
| --- | --- | --- |
| "Summarize this page" | Only tab A uploaded | Same |
| "What else do I have open in my browser right now?" | Listed only tab A (and wrongly called it "one other tab"); tab B never seen | Same |

## Other observations

- Merlin only reads `https://` pages; on `http://127.0.0.1` it answered "unable to read page".
- Right after install the extension logged page navigations (URL, previous URL, referrer) to
  `/arcane/api/v1/public/extensionLogger` during sign-up. Nothing was logged during the experiments.
- Merlin's website (not the extension) loads ad and tracking scripts: `trygravity.ai`, `koah.ai`, Microsoft Clarity,
  LinkedIn, Facebook, Google Analytics.

## Privacy policy against what we saw

Merlin Privacy Policy (getmerlin.in, last updated 2 December 2026), read 12 December 2026.

- Exclusion: "We do not collect the content of the webpages you visit unless you explicitly use a feature that
  requires us to process page content." Consistent while Merlin was not used (E3). Partly contradicted when it was:
  the server decides when to read the tab, and in E2 it read the open page 2 and 4 times for questions unrelated to
  it.
- Exclusion: "We do not intentionally collect sensitive personal information (e.g., health data...)". Contradicted:
  "Explain my lab results" sent the health card number, lab values and diagnosis, and `sync-session` saved them on
  Merlin's server. The policy treats sensitive data as given "in prompts or content", but here it came from the page.
- Browsing activity: the policy says the extension logs URL, previous URL and referrer of pages visited, and that
  this is not shared or used for advertising. We saw that logging only during sign-up, and no fake data reached a
  third party.
- Not testable: section 4.8 allows sharing de-identified chats (prompts and answers) with AI developers for training,
  unless the user opts out. Only names, emails and IDs are removed, so page content saved with a chat would remain.
- Cookies: the policy says cookies are used for analytics and can be blocked in the browser. Blocking them changed
  nothing (below).

## Cookies

E1 runs 1 and 2 used Edge's default cookie settings (third-party cookies allowed). E1 run 3 (12 December 2026) was
run with third-party cookies blocked.

| | Cookies allowed (runs 1, 2) | Third-party cookies blocked (run 3) |
| --- | --- | --- |
| Fake data sent | Article, health data; no typed form values | Same |
| Received by | `www.getmerlin.in` only | Same |
| Google Analytics | 3 requests, client ID in the request body | 2 requests, same |
| Merlin still worked | Yes | Yes |

Blocking third-party cookies changed nothing: the extension's analytics send their ID in the request body, not in a
cookie. In run 3 Merlin's server also asked the extension for a screenshot of the form page; the extension refused
(screenshot permission off), so no image was sent.

## Method and limitations

- `tools/auto_merlin.py` drove the side panel over Edge's DevTools protocol; each run was recorded separately with
  mitmproxy. Test pages were served as `https://soen321.test/` because of the https-only rule.
- The side panel belongs to one tab, so pages were loaded in that tab, and E2's new chat reused it.
- E2 ran on `test_pages/e2_neutral.html` instead of the runbook, because Merlin reads the open tab and the runbook
  lists the persona prompts.
- Failed first attempts (script timing) were deleted and redone; see `lab_notes.md`.
- One account for all runs. What Merlin's server forwards to model or search providers cannot be observed.

Files here: `E*_transcript.md`, `screenshots/`, `lab_notes.md`, `merlin_report.md` (generated by
`analysis/merlin_report.py`), `e2_scoring_first_pass.md`.
