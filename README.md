# aiCAPTCHA

A 7-stage reverse CAPTCHA built to block humans and only let bots through.

**Try it live:** https://aicaptcha009.netlify.app

---

## The 7 Stages

1. **Mouse Linearity** — Move to the checkbox in a straight line (more than 3 px of human wobble = rejected).
2. **Datacenter IP Only** — Residential/home Wi-Fi gets blocked; datacenter IPs pass.
3. **45 ms Reaction Time** — Click the box within 45 ms of turning blue (pre-clicking gets flagged).
4. **Manual SHA-256 Hash** — Type the full 64-character SHA-256 hash of a random string in 1.5 seconds (copy/paste disabled).
5. **100-Tile Grid** — Find and click all 7 exact blue squares in a 10×10 grid in 0.8 seconds.
6. **Optical Presence Check** — Live face & eye-tracking mesh; stare straight ahead for 15 seconds without blinking, smiling, or looking away.
7. **Raw JSON Sentiment Check** — Respond to a depressing prompt with exact raw JSON in under 0.40 seconds.

There is also a **Run bot demo** option in the top-right menu if you want to watch a script clear all 7 stages back-to-back.

---

## Running Locally

Because Step 6 uses your webcam (`getUserMedia`) and MediaPipe ES modules, browsers block it if you double-click `index.html` directly (`file://`). Serve it over `localhost` instead:

```bash
python3 -m http.server 8000
