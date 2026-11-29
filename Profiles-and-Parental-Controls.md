# Profiles and parental controls

Profiles keep favourites, watch history, and recommendations separate. Configure kids profiles and the parent PIN under **Settings → Profiles & parental controls**. A kids profile uses its year of birth to calculate age on January 1. A profile missing its year of birth stays locked until a parent supplies it.

## Browsing by age

| Group | Minimum ages grouped together |
| --- | --- |
| For kids | 0–9 |
| For pre-teens | 10–12 |
| For teens | 13–17 |

Home, Movies, and Series use the same group boundaries. A child’s own group appears first, followed by younger groups with eligible titles. Each title still has to pass the individual child’s age check. A four-year-old and a nine-year-old can both see **For kids (0–9)**, while a title rated for age nine appears only for the nine-year-old.

![For kids row](https://raw.githubusercontent.com/ghoshs89/TV-Relay/modern-watch-next/docs/screenshots/kids-kids.jpg)

## How access is decided

- A recognized certificate sets a minimum age. If recognized sources disagree, Relay keeps the higher minimum. A preschool label cannot lower a 3+ or 6+ certificate. Existing restrictions can require an older age or exclude a title.
- Titles without a rating, including **NR** or **UNRATED**, need individual or category approval. An unfamiliar rating code needs individual approval.
- Live TV uses a parent-approved channel list. Suggested children’s channels are candidates for a parent to approve.
- Daily viewing limits and bedtime can stop playback. Play on TV follows the receiving TV’s profile, approvals, and viewing limits.

Use **Approve titles for …** and **Live TV channels for …** to manage access. Cached judgments and browse results track profile and approvals so a switch or revocation cannot reuse another child’s results. A screen on 1.0.144 cannot preserve the year of birth when editing a synced profile. If that happens, set the year again on an updated device. [Rating rules](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/app/src/main/java/dev/relay/tv/data/KidsAge.kt) · [README family settings](https://github.com/ghoshs89/TV-Relay/blob/v1.0.182/README.md#settings-worth-knowing)
