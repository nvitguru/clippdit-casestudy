<p align="center">
  <img src="assets/og-cover.png" alt="Clippdit" width="820">
</p>

<h1 align="center">Clippdit: Case Study</h1>

<p align="center">
  <b>Turns long videos into short vertical clips with captions, hook titles and the speaker always in frame.</b><br>
  Laravel 13 · PHP 8.4 · Filament 5 · MySQL 8 · Redis · Modal (GPU workers) · WhisperX · OpenCV · Claude (Anthropic API) · Stripe · Tailwind v4
</p>

---

Podcasters and video creators sit on hours of long-form video, and the short clips that actually find new viewers
take an editor hours per episode: find the moment, cut it on a clean sentence, reframe a wide two-person shot to 9:16,
burn in captions, write a title, post it on three platforms. Clippdit does that work in minutes. A creator uploads an
episode; Clippdit transcribes it, an AI reads the whole transcript for complete stories, and each pick becomes a
vertical clip that follows whoever is talking. The creator reviews every clip and decides what gets posted, and when.

This repository is a **portfolio case study**: a public overview of the product, architecture and engineering. The
full application source is private and available to reviewers on request.

> **Status:** live in production at [clippdit.com](https://clippdit.com) with paid plans on live Stripe billing,
> currently in invite-only early access ahead of a public launch.

---

## The product

<p align="center">
  <img src="assets/home.png" alt="Clippdit homepage" width="900">
</p>

| | |
|---|---|
| **Upload anything long** | Direct-to-storage uploads up to 8 GB, Google Drive picker or a Dropbox link. Clippdit never downloads from YouTube or streaming sites: members bring files they own or have permission to clip. |
| **AI moment picking** | The whole transcript is read for complete stories (a strong opening, an arc and a payoff), each scored 0 to 100. An optional focus ("every story about pricing") steers the picks, and "Find more clips" runs again on the same video while avoiding what was already used. |
| **Clean edges** | Clip boundaries snap to word timings and to sentence starts and ends, then are checked again against the length rules, so a clip never starts mid-sentence or runs past its limit. |
| **Speaker in frame** | A wide shot of two people becomes a steady 9:16 crop that follows the person who is talking (details below). |
| **Captions and brand kit** | Word-by-word animated captions in several styles, a hook title, a logo, colours and a custom font per channel, and caption translation into Spanish, French, Portuguese and German. |
| **Edit without an editor** | Move the start or end to any word, fix a caption word, change the title, and the clip re-renders in about 30 seconds. |
| **Post and schedule** | YouTube Shorts upload directly, now or on a schedule; TikTok and Instagram get a ready-to-post page with the video, caption and tags. Nothing is ever posted without the member's click or a time they chose. |
| **Autopilot** | On the top plan, new episodes are picked up from a show's video feed, clipped, and spread over the member's best posting times, with a weekly results email and view counts pulled back from YouTube. |
| **Clipper mode** | Members who clip for paid campaigns get per-campaign length and tag rules, pending caps and a submit timer. Clippdit never submits to those marketplaces for them. |

<p align="center">
  <img src="assets/video-folder.png" alt="A video's clips with scores, captions and posting status (demo data)" width="900">
</p>

<p align="center">
  <img src="assets/clip.png" alt="A posted clip with its YouTube link and view count (demo data)" width="900">
</p>

<sub>App screenshots use a demo workspace with made-up shows and illustrated frames.</sub>

---

## Architecture

```mermaid
flowchart TD
    M[Member] --> Web["Laravel 13 app<br/>Blade + Tailwind, Filament admin"]
    Web --> Up["Presigned direct upload"] --> Spaces[(Object storage<br/>DigitalOcean Spaces)]
    Web --> Q[(Redis queues<br/>default · episodes · renders)]
    Q --> Ep["Episode lane: transcribe + pick"]
    Q --> Rn["Render lane: one clip per job"]

    Ep --> GPU["Modal GPU worker<br/>WhisperX large-v3-turbo + alignment<br/>optional diarization"]
    GPU --> Spaces
    Ep --> Claude["Claude (Anthropic API)<br/>JSON-schema moment picks, titles, captions"]
    Claude --> Rules["Rules in code: length, overlap, banned topics,<br/>sentence snapping, scores"]
    Rules --> Rn
    Rn --> CPU["Modal render worker<br/>OpenCV face + speaker tracking, ffmpeg"]
    CPU --> Spaces

    Web --> YT["YouTube Data API<br/>upload, channel check, view counts"]
    Web --> Stripe["Stripe (Cashier)<br/>plans, minute packs, add-ons"]
    Web --> API["REST API + remote MCP server"]
    Web --> Mail["Mailgun<br/>branded transactional email"]
    Web --> Hub["Partners hub<br/>signed affiliate events"]
```

- **App server:** one Laravel 13 / PHP 8.4 application on a DigitalOcean droplet with MySQL 8 and Redis. Four
  supervisor workers handle the default queue, and the scheduler runs dedicated lanes (three render lanes, two
  episode lanes) so a short render never waits behind an hour-long transcription.
- **Heavy work runs off-box on Modal,** billed per second and scaled to zero. Transcription runs on a GPU image with
  WhisperX; renders run on a lean CPU image (ffmpeg and OpenCV only) that starts in seconds. The app server stays
  small because it only orchestrates.
- **Storage:** episodes and clips live in object storage. Uploads go straight from the browser to storage through
  presigned URLs, and workers read and write the same way, so large files never pass through the web server.
- **Measured cost:** about $0.26 of compute and AI per hour of source video, read back from the app's own cost meter.

---

## Engineering highlights

**The model proposes, the code decides.** Claude reads the transcript and returns candidate moments through a strict
JSON schema (start, end, hook title, reason, score). Every rule that matters is then enforced in code, not trusted to
the model: minimum and maximum length, no overlap with clips already made from the same video, a campaign's banned
topics, and scoring. A pick that breaks a rule is trimmed or dropped, never posted as is.

**Sentence-snapped edges with a length guard.** A clip that starts on "...and that's why" or ends mid-word feels
broken. Boundaries are moved to word timings, a leading sentence tail is dropped, a mid-sentence start backs up to
the sentence start, and the end finishes the sentence. Each change is applied only if the clip still fits the length
rules; a pick that runs over is trimmed back to the last sentence end that fits.

```php
// Each edge move is kept only if the clip still fits the campaign's limits.
$fits = fn (int $s, int $e) => ($e - $s) >= $minMs && ($e - $s) <= $maxMs;
```

**Active-speaker framing.** The render worker samples the clip, finds faces and landmarks with OpenCV's YuNet model,
and measures each person's mouth movement frame to frame (from a mouth box anchored to the landmarks, so head
movement cancels out). While words are being spoken, the person whose mouth moves most is the speaker; when the
transcript carries speaker labels, each label is matched to the face that talks during it. Hysteresis stops the crop
from ping-ponging between people, and the face path becomes steady shots (hold still, cut only on a real move) that
ffmpeg applies as a crop expression.

**Posting only on the member's say-so.** Uploads to YouTube happen only from a click or a time the member picked.
A daily cap tied to the API quota is enforced in the scheduler (Pacific day, matching the quota reset), failures are
reported to the member instead of retried in a loop, and Clippdit never deletes, edits or comments on a video.

**Google user data handled to the letter.** OAuth tokens are stored encrypted. View counts are kept only for Shorts
Clippdit posted in the last 60 days, refreshed at least every 30 days, deleted when they can no longer be refreshed,
and deleted immediately when a member disconnects. Disconnecting also revokes the token with Google. The privacy
policy describes exactly what the code does, and a test proves each rule.

**Billing that never surprises anyone.** Stripe Cashier runs three monthly or yearly plans, one-time minute packs that
roll over and are used only after the plan's minutes run out, and a translation add-on. There is no automatic top-up
and no overage billing, ever: when minutes run out, the member decides.

**API and MCP connector.** Pro members get account-scoped API keys (shown once, stored hashed) for a small JSON API:
list videos and clips, read a clip's per-platform caption and hashtags, add a video by link, and find more clips.
The same actions are exposed as a remote **MCP server**, so an assistant such as Claude can work with a member's
clips directly ("which clip from this week scored highest? give me its TikTok caption"). Neither surface can post or
submit anything: posting stays with the member.

<p align="center">
  <img src="assets/api-docs.png" alt="Clippdit API and MCP documentation" width="900">
</p>

**Affiliate events with fraud checks.** Referrals are captured in a first-party cookie and reported to a shared
partner hub as HMAC-signed events (sign-up, payment net of tax, refund). A self-referral check compares the referred
account with its partner by a hashed, normalized email, a keyed hash of the network address and the payment card
fingerprint. A match never blocks anyone: the event is flagged, the commission is held for review and an admin is
alerted.

---

## Testing

- **193 automated tests** (Laravel feature and unit tests), run against fake drivers for the AI, the GPU worker,
  storage, Stripe, YouTube and the partner hub, so the suite needs no network and no keys.
- The suite covers, among other things: sentence snapping and the length guard, overlap and banned-topic rules,
  posting only on the member's action, the YouTube daily cap, view-count retention and deletion on disconnect,
  billing and minute packs, API key scoping, signed affiliate events and the self-referral check, and the branded
  email templates.

---

## Tech stack

- **Backend:** PHP 8.4, Laravel 13, Filament 5 (admin), Laravel Cashier (Stripe)
- **Data:** MySQL 8, Redis (cache, sessions, queues), DigitalOcean Spaces (S3-compatible object storage)
- **Video pipeline:** Modal (per-second GPU and CPU workers), WhisperX (faster-whisper large-v3-turbo with forced
  alignment, optional diarization), OpenCV YuNet face detection, ffmpeg
- **AI:** Anthropic Claude via the official PHP SDK with JSON-schema structured outputs, behind a contract with a Fake
- **Integrations:** YouTube Data API v3, Google Drive picker, Dropbox, Mailgun, a shared partner hub
- **Frontend:** Blade, Tailwind CSS v4 and Vite; no SPA framework
- **Testing:** PHPUnit feature and unit suite (193 tests) on fake drivers

---

## About

Clippdit is a product of Social Points Media, LLC. **Jessie Martin** was the project manager.

- 📧 [nvitguru@gmail.com](mailto:nvitguru@gmail.com)
- The complete source is maintained privately and can be shared with reviewers on request.

---

<sub>© 2026 Jessie Martin. All rights reserved. This case study is for evaluation of the author's work. "Clippdit"
branding belongs to its owner; YouTube, TikTok, Instagram, Google, Stripe, Modal, Mailgun and Anthropic are trademarks
of their respective owners. See <a href="LICENSE">LICENSE</a>.</sub>
