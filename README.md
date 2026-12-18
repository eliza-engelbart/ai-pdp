# ai-pdp

Product development process for AI to follow, built on the scientific method: falsifiable hypotheses, pre-registered tests, measured results and quantified uncertainty.

**For AI agents:** start with [MASTER.md](MASTER.md). It routes you through each stage and tells you which skill file to load. Point an agent at an idea, and it follows that process.

## Repository layout

| File | What it is |
|------|-----------|
| [AGENTS.md](AGENTS.md), [CLAUDE.md](CLAUDE.md) | Entry points that send an agent to MASTER.md |
| [MASTER.md](MASTER.md) | Router: stage map, gates, exit checks |
| [skills/01-brief-and-workspace.md](skills/01-brief-and-workspace.md) | Brief, permissions, workspace, artifact index, decision log |
| [skills/02-market-research.md](skills/02-market-research.md) | Researching comparable products in the market |
| [skills/03-choose-the-test.md](skills/03-choose-the-test.md) | Picking the smallest honest test |
| [skills/04-build-the-product.md](skills/04-build-the-product.md) | Building and verifying the product |
| [skills/05-articulate-ideas.md](skills/05-articulate-ideas.md) | Writing clearly and honestly |
| [skills/06-model-economics.md](skills/06-model-economics.md) | Fees, net per order, break-even CPC, scenarios |
| [skills/07-offer-and-launch-gate.md](skills/07-offer-and-launch-gate.md) | Private draft and release gate |
| [skills/08-test-fulfill-learn.md](skills/08-test-fulfill-learn.md) | Testing, fulfillment, support, decisions |
| [skills/09-script-videos.md](skills/09-script-videos.md) | Scripting walkthrough videos |
| [skills/10-produce-video.md](skills/10-produce-video.md) | Narration, recording, verification, delivery |
| [skills/11-handoff-and-repeat.md](skills/11-handoff-and-repeat.md) | Handoff and starting the next run |
| [skills/12-hypotheses-and-experiments.md](skills/12-hypotheses-and-experiments.md) | Falsifiable hypotheses, pre-registered tests, sample sizing |
| [skills/13-metrics-and-instrumentation.md](skills/13-metrics-and-instrumentation.md) | Funnel metrics, instrumentation, unit economics, sensitivity |
| [skills/14-momentum-and-price-range.md](skills/14-momentum-and-price-range.md) | Trends, timeliness, patterns, and a price range with evidence |
| [skills/15-zero-spend-and-approval-handoff.md](skills/15-zero-spend-and-approval-handoff.md) | Build with no payment method, then hand the admin an approval package |

---

# The Playbook: Build and Run a Business with Skydive

*Source: the Skydive business playbook. It is a practical playbook for researching, building, testing and operating a small digital-product business. Start with a specific buyer and a narrow problem; treat every price, conversion rate and demand claim as a hypothesis until measured.*

## Prerequisites

- **Core setup:** a Mac with internet, the ChatGPT desktop app with Skydive, and Safari. The owner supplies the brief, signs in and handles verification.
- **Google account** (accounts.google.com): Gmail for the business inbox; Drive for storage; Docs for products; Sheets for research and economics; Slides for covers and thumbnails. Sites is optional for a landing page.
- **Gumroad account** (gumroad.com): create private product drafts and deliver files. Before selling, the owner completes identity and payout setup and approves publication.
- **Built-in Mac apps:** Finder for local files, Notes for the research log and checklist, TextEdit for scripts, Preview for PDF checks, Screenshot and QuickTime Player for recording, trimming and playback.
- **Research and design:** public listings on Etsy or Gumroad and official sources in Safari. Google Fonts can be used to find and download fonts. Use Font Book for local fonts and Feather Icons when useful; retain its MIT notice.
- **For a narrated walkthrough:** TTSMaker (ttsmaker.app) for voice audio, Screen Recording and QuickTime Player for visuals, and FFmpeg or a video editor to combine tracks. Approve sharing the script and any software installation first.
- **For paid ads:** access to Google Ads or Meta Ads Manager, a measurement plan and an owner-approved budget and payment method. These are not needed to build a draft; no ad spend is implied.

## 1. Set the brief and operating rules

Tell Skydive the goal, budget, target customer, deadlines and what it may do independently. Define what needs owner approval: spending, publishing, outreach, sharing, account connections and sensitive information. Keep a decision log with the offer, assumptions, next gate and owner. The working example began with $10 and a long-term million-dollar ambition; neither is a revenue forecast.

*Skill:* [01-brief-and-workspace](skills/01-brief-and-workspace.md)

## 2. Assemble the workspace

Use Skydive to research and operate the desktop. A signed-in Google account provides Gmail, Drive, Docs, Sheets, Slides and Sites. Use Notes for a sourced research log, a separate artifact and link index, and operating guidance. Keep local working files and exports in a clearly named folder, with versions and dates. Use Preview to inspect PDFs and Safari for research and account workflows. The owner handles sign-in codes, identity and payout details.

Add tools only when needed: Gumroad for private product drafts and delivery; Google Fonts for optional typefaces; Feather Icons for optional visual assets; TTSMaker for narration; macOS screen recording and QuickTime for capture and trim. Check current prices, terms, permissions and privacy before using any service. Obtain approval before installing software or sending private business text to a new service.

*Skill:* [01-brief-and-workspace](skills/01-brief-and-workspace.md)

## 3. Research exemplars and choose a test

Search marketplaces and official sources for comparable offers. Record the URL, date, buyer, format, price, scope and evidence of purchases. Separate item-level reviews or purchase indicators from shop-wide sales; a listed price or one review is not proof of our demand. Check rights and use exemplars as models, not material to copy. Compare free alternatives, customer pain, differentiation, build time, fulfillment and scale against the budget.

Pick the smallest original offer that can be tested honestly. Write a one-sentence promise, target buyer, deliverables, tentative price and next test. For dated information, cite the official source and recheck eligibility and deadlines before distribution. Record unknowns rather than inventing sales or metrics.

*Skills:* [02-market-research](skills/02-market-research.md), [03-choose-the-test](skills/03-choose-the-test.md)

## 4. Build and check the product

In Google Docs, draft the actual usable pages, not just a sales description. For a printable, define page size, purpose and writing space; for a guide, provide a timed flow and specific prompts; for a service, create intake, output, fact-check and revision templates. Use the business style guide: legible headings and body text, clear hierarchy, beige #FAF9F5 and evergreen #0E3E17. Use icons only where helpful and include the Feather MIT notice when required.

Review the content for accuracy, rights, clarity and generic AI-writing tells. The reference is Wikipedia's [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing); avoid em dashes and inflated claims. Print preview every page, check page breaks and writing room, export a PDF, then open it in Preview and verify page count, complete content and readability. Keep the source and final PDF together. Make a cover, thumbnail and genuine sample in Slides or another suitable tool; add descriptive alt text and a text alternative where needed.

*Skills:* [04-build-the-product](skills/04-build-the-product.md), [05-articulate-ideas](skills/05-articulate-ideas.md)

## 5. Model the economics before buying traffic

In Sheets, track price, platform and processing fees, refunds, costs, conversion and acquisition cost. Recheck the account's current fee schedule. Net per order is price minus percentage fees, fixed fees and other variable costs. Break-even cost per click is net per order times click-to-purchase conversion, before fixed costs and taxes. Test several conversion and refund scenarios; assumptions are not measured results. Keep spend within the approved budget and do not launch ads without authorization.

Example from this work: under the then-displayed Gumroad bank-account assumptions of 10% plus $0.50 and 2.9% plus $0.30, a $2.99 sale leaves about $1.80 before refunds and other costs. At an illustrative 2% conversion, break-even CPC is about $0.036. This is arithmetic, not a quote or forecast; rates and actual conversion must be checked again.

*Skill:* [06-model-economics](skills/06-model-economics.md)

## 6. Prepare the offer and launch gate

Create a private product draft in Gumroad with the real PDF, accurate page count, price, cover, thumbnail, sample and concise description. Save, reload and confirm the correct version is attached. If a bundle duplicates files, update the bundle whenever an individual product changes. Prefer a direct product link as the eventual ad destination rather than making a separate site for every product.

Before release, verify checkout, delivery, refund terms, taxes, accessibility, mobile display and permissions. The owner completes identity and payout setup directly. Get the required approval for publication or legal terms; a draft is not a live offer. If payout or another gate is incomplete, label the offer unpublished and keep working on reversible preparation.

*Skill:* [07-offer-and-launch-gate](skills/07-offer-and-launch-gate.md)

## 7. Test, fulfill and learn

Set one test question and a bounded channel, budget and success criterion. Check channel rules, then get permission for public posts or messages. Record impressions, clicks, orders, refunds and time spent in the scorecard. Leave unobserved numbers blank. Compare actual results with the assumptions and decide whether to revise, stop or scale.

For a service, collect only the facts needed, draft from the customer's supplied information, check claims and marketplace rules, deliver through the agreed channel, and track revisions. For a recurring digest, maintain a source tracker with official links, check dates and eligibility on every cycle, and log a checked date. Review the inbox, orders and support queue regularly; draft replies and send only within the owner's approved communication scope. Escalate refunds, disputes or material commitments.

*Skill:* [08-test-fulfill-learn](skills/08-test-fulfill-learn.md)

## 8. Make a colleague-style walkthrough

List every artifact and its status. Write a brief conversational script with a high-level category overview, then one section per product: what it does, a grounded comparable, proposed price and next step. Distinguish evidence from untested demand. Save the script locally.

Choose a natural free TTS voice. After approval to share the script with the chosen service, generate and download the audio at the requested speed. Preview it and note section timings. Open the real artifacts in Preview or the browser, fit each page legibly, and record the screen while playing narration. Allow enough time for each view. Trim the start and end in QuickTime; play the beginning, transitions and end to verify synchronization, sound and framing. Restore any temporary recording settings.

Keep the script, audio, source exports and final MOV together. Upload the verified video to Drive and share with the intended recipient only after confirming the destination and access. Check that upload and delivery succeeded.

*Skills:* [09-script-videos](skills/09-script-videos.md), [10-produce-video](skills/10-produce-video.md)

## Repeatable handoff checklist

Brief and permissions; research log with sources and dates; decision and test hypothesis; editable source files; verified PDF and sample images; listing draft and direct link; fee and funnel scorecard; fulfillment and support templates; owner-only payout gate; script, TTS audio and verified video; artifact index with current version and next action.

*Skill:* [11-handoff-and-repeat](skills/11-handoff-and-repeat.md)

## Working examples and references

The artifact index in Notes identifies the Weekly Reset, Pride and Prejudice Kit, Book Club Conversation Guide, Starter Bundle, Deadline Radar sample and Listing Makeover materials. Check the index and account before using any version: drafts, payout status and demand can change. The bundle's individual PDFs must be maintained separately. Deadline Radar is dated and must be rechecked. Listing Makeover was published, but orders and demand were not established.

- Writing reference: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing
- Fonts: https://fonts.google.com
- Icons and license: https://feathericons.com and https://github.com/feathericons/feather
- Gumroad fee reference: https://gumroad.com/help/article/66-gumroads-fees
- TTS: https://ttsmaker.app
