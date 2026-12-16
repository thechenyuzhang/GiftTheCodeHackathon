# Gift the Code • Second Harvest raffle intake

The 2016 hackathon challenge was to reduce manual transcription of raffle information for Second Harvest. This prototype connects buyer intake, campaign views and an organizer dashboard.

![Buyer import form with example addresses](docs/previews/buyer-form.png)

## How it works

Start at [buyer intake](addbuyers.html), inspect [the champion dashboard](Championdash.html) and compare [the organizer view](Secondharvestdash.html). [The PHP import code](upload.php) is a separate backend artifact. The generic [form gallery](forms.html) demonstrates controls.

For a safe walkthrough, serve the static pages only and open `/addbuyers.html`. Do not enter donor information. The historical PHP scripts now read `RAFFLE_DB_PASSWORD` from the environment. Database setup and imports require a disposable test database.

## Local setup

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## Results and limits

The buyer page and form gallery opened in Chromium without the earlier chart and date-picker initialization errors. No records were submitted, imported or emailed.
