# Nakhlati (نخلتي) – "my palm"

**Tatweer Hackathon, Edition 2 · Track 2: Community · Team Shaheen**

Adopt a real palm on a Liwa farm, follow it through the year, and choose what happens to its dates.

---

## The problem

Hundreds of thousands of people visit Al Dhafra each year for the Liwa Festival and the Liwa Date Festival, but most of the value leaves with them.

- **Farmers** earn mostly at harvest time and rarely keep a direct link with the visitors who buy from them.
- **Visitors** have no reason to stay connected or to come back outside the festival season.
- **Young people in Liwa** have few paid roles in the visitor economy.

## Our idea

At the festival, a visitor scans a QR code and adopts a real palm on a Liwa farm. Through the year they get short updates on their palm, filmed by local young people. At harvest, they choose what happens to their dates:

1. **Collect** them from the farm
2. **Deliver** them anywhere in the UAE
3. **Donate** them to iftar meals in Al Dhafra

Farmers set their own prices and get paid before harvest.

## Who uses it

| User | What they do |
| --- | --- |
| Visitor | Scans the QR code, picks a palm, adopts it, follows updates, chooses collect, deliver or donate |
| Farmer | Lists palms, sets prices, sees who adopted each palm |
| Young person from Liwa | Films and posts short palm updates and is paid per update |

## Visitor flow

```mermaid
flowchart LR
    A[Scan QR code at the festival stand] --> B[Browse palms from Liwa farms]
    B --> C[Open a palm: farm, photo, price]
    C --> D[Adopt the palm]
    D --> E[Get updates through the year]
    E --> F{At harvest}
    F --> G[Collect from the farm]
    F --> H[Deliver in the UAE]
    F --> I[Donate to iftar in Al Dhafra]
```

## What we will build

A mobile-first web app in Arabic and English with:

- A palm list and a page for each palm (farm, photo, price, updates)
- An adoption form with the three harvest options
- A QR code that opens the app at the festival stand
- A farmer page for adding palms and setting prices
- A simple way to post photo and video updates for each palm

## Plan

| Dates | Step |
| --- | --- |
| 10–12 Dec | Build the core flow: palm list, palm page, adoption form, harvest options, QR code |
| 11–14 Dec | Contact 2–3 Liwa date farms to agree on real palms, photos and prices; find local young people to post updates |
| By 15 Dec | Test the working flow with at least 2 real people (a farmer and visitors) and record what confused them |
| 15–18 Dec | Fix what the test showed, add the farmer page and updates, finish the Arabic version |
| 19 Dec | Final submission: repository, short demo video and test notes |
| 25–27 Dec | Run a live adoption stand with a real QR code at the demo days in Liwa |

## How we will know it works

- A visitor can adopt a palm on their phone in under two minutes.
- At least one Liwa farmer agrees to list palms.

## Status

**Check-in 2 (10 Dec):** idea, user flow and plan are done. The prototype is being built now.

## Team Shaheen

- Samuel Tadesse Awlew (leader)
- Eyob Shimelis Asfaw
