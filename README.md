# Digital Safety Companion

An interactive digital safety tool for people leaving abusive relationships, domestic violence advocates, and anyone who wants better online privacy habits.

**Live tool → [whygenwhy.github.io/digital-safety-companion](https://whygenwhy.github.io/digital-safety-companion)**

---

## What this is

Digital Safety Companion is a free, open source, no-login interactive guide that helps people:

- Audit shared accounts (Google, Apple, family plans) and understand what access they create
- Check their devices for stalkerware or unwanted monitoring
- Review and clear their digital footprint (location history, activity data, photo metadata)
- Protect their Google account — location tracking, activity controls, security checkup
- Safely separate shared digital accounts when leaving a relationship
- Support children's digital safety and co-parenting arrangements
- Understand risks specific to older adults and elder digital abuse
- Find resources for image-based abuse (non-consensual intimate images), with separate guidance for the US and Australia

It also includes a week-by-week plan so the process feels manageable rather than overwhelming, and a plain-English glossary of technical terms.

The tool is designed for three audiences:
- **People looking after their own safety** — at any level of risk
- **Frontline workers and DV advocates** — with session guidance and specialist resources
- **Anyone wanting better digital hygiene** — regardless of their situation

---

## Design principles

- **No login, no data stored** — everything runs in your browser; nothing is sent anywhere
- **No FUD** — calm, empowering tone throughout; risk is communicated factually, not alarmingly
- **Device-specific** — separate Android and iPhone paths throughout
- **Jurisdiction-aware** — resources for the US and Australia are clearly labelled
- **Free-first** — free and open source options are always listed alongside paid alternatives, with honest notes on their limitations
- **Advocate-safe** — guidance for frontline workers includes legal cautions (e.g. not using your own device when handling intimate image reports)

---

## Who it's for

This tool was built with the domestic violence community in mind, particularly:

- People leaving relationships where a partner has had access to their accounts or devices
- DV shelter workers and technology safety advocates
- Older adults experiencing digital abuse or family-facilitated account takeover
- Anyone who has experienced or is concerned about non-consensual sharing of intimate images

It is also suitable for anyone who simply wants to improve their everyday digital privacy, regardless of their situation.

---

## How to use it

**No installation needed.** Just visit the link above in any browser.

If you want to run it locally:

1. Download or clone this repository
2. Open `index.html` in any web browser
3. That's it — no Node, no npm, no build step required

```bash
git clone https://github.com/whygenwhy/digital-safety-companion.git
cd digital-safety-companion
open index.html   # macOS
# or double-click index.html in your file explorer
```

---

## How to contribute

Contributions are welcome, particularly:

- Corrections or updates to specific steps (platform UIs change frequently)
- Additional jurisdiction-specific resources (currently US and Australia)
- Translations
- Accessibility improvements
- Content reviewed by DV advocates or legal professionals

Please open an issue before submitting a large pull request so we can discuss the change first.

**Content accuracy matters here.** If you're updating safety guidance — especially anything related to legal resources or stalkerware detection — please include a source or rationale in your PR description.

---

## Relationship to existing resources

This tool is intended to complement, not replace, existing resources. The following organisations do deeper work in this space and are linked throughout the tool:

- [Safety Net — NNEDV](https://www.techsafety.org) (US)
- [eSafety Commissioner](https://www.esafety.gov.au) (Australia)
- [Coalition Against Stalkerware](https://stopstalkerware.org)
- [Cyber Civil Rights Initiative](https://cybercivilrights.org) (US, image-based abuse)
- [StopNCII](https://stopncii.org) (global, image hashing tool)
- [WESNET Safety Net Australia](https://wesnet.org.au)

---

## A note on scope and perspective

This tool was built from a specific set of experiences and perspectives, with input from the domestic violence advocacy community. It reflects what felt most useful and most overlooked in existing resources.

That means it has gaps. It currently covers US and Australian resources most thoroughly. It is more detailed on Google and Apple ecosystems than on others. It reflects the experiences of people in heterosexual relationships more than others, and of adults rather than teens. The threat models covered are primarily intimate partner surveillance and coercive control — not, for example, state-level surveillance or workplace monitoring.

Contributions that expand the tool's scope — additional jurisdictions, other ecosystems, other communities — are very welcome. Please open an issue to discuss before contributing significant new content.

---

## Disclaimer

This tool provides general information only. It is not legal advice. Laws, platform interfaces, and product availability change — always verify steps against current platform documentation. Commercial products listed in this tool are a starting point only, not referrals or endorsements.

If you are in immediate danger, contact your local emergency services.

---

## License

MIT — free to use, adapt, and redistribute with attribution. See [LICENSE](LICENSE) for details.

---

## Acknowledgements

Built with care for the domestic violence community and the advocates who support them.
Resources and framing informed by the work of NNEDV Safety Net, WESNET, eSafety Commissioner, and the Clinic to End Tech Abuse (CETA) at Cornell Tech.

This project was vibecoded with the assistance of AI tools including Claude (Anthropic), Gemini (Google), and others. Content was reviewed and edited by a human throughout.
