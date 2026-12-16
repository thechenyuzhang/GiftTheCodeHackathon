# Gift the Code · Second Harvest raffle intake

The 2016 hackathon challenge was to reduce manual transcription of raffle information for Second Harvest. This prototype connects buyer intake, campaign views and an organizer dashboard.

![Buyer import form with example addresses](docs/previews/buyer-form.png)

Our seven-person team worked with Second Harvest during Capital One's Gift the Code Hackathon. The design challenge was to make a busy volunteer's first pass at collecting information useful to the people who would later organize the records.

## Follow one fictional raffle entry

Imagine an organizer receiving a handwritten buyer record for a community fundraiser. Every extra transcription step offers another opportunity to misspell a name or count the same entry twice. The prototype separates the place where information enters the system from the screens where people review it.

| View | Question to ask |
|---|---|
| Buyer intake | Which fields does a volunteer need to provide? |
| Campaign dashboard | Can a campaign lead see what belongs to their campaign? |
| Organizer dashboard | Can the organizer reconcile the overall figures? |

Use invented records for any demonstration. A useful next test would import the same fictional row twice in an isolated database and inspect both dashboard totals. That experiment would test duplicate handling, which the static preview cannot establish.

## Implementation

Start at [buyer intake](addbuyers.html), inspect [the champion dashboard](Championdash.html) and compare [the organizer view](Secondharvestdash.html). [The PHP import code](upload.php) is a separate backend artifact. The generic [form gallery](forms.html) demonstrates controls.

For a safe walkthrough, serve the static pages only and open `/addbuyers.html`. Do not enter donor information. The historical PHP scripts now read `RAFFLE_DB_PASSWORD` from the environment. Database setup and imports require a disposable test database.

## Run locally

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Verification and limits

The buyer page and form gallery opened in Chromium without the earlier chart and date-picker initialization errors. No records were submitted, imported or emailed.

The main contribution of the prototype is the proposed handoff between roles. To claim a reduction in administrative work, a follow-up would need to compare time per entry and correction rates against the original manual process.
