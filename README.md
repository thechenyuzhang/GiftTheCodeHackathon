# Gift the Code · From a raffle sheet to a buyer list

Our seven-person team worked with Second Harvest at Capital One's 2016 Gift the Code Hackathon. We wanted volunteers to record raffle information once and let campaign leads and organizers use it without retyping it.

The current [buyer form](addbuyers.html#L86-L98) names the email field, accepts multiple addresses and uses a multipart POST for CSV uploads. Those details matter to the person responsible for the next step.

![Buyer intake with sample addresses](docs/previews/buyer-form.png)

## Follow one fictional address

| Handoff | What the archive shows |
|---|---|
| Volunteer | The form accepts `buyer@example.org` or a CSV of email addresses. |
| Import | [The PHP example](upload.php#L253-L300) reads a fixed, multi-column seller file. The form and importer expect different records. |
| Campaign lead | [The champion view](Championdash.html) presents ticket and buyer totals. |
| Organizer | [The Second Harvest view](Secondharvestdash.html) presents event and sales totals. |

The screens describe the intended handoff. Proving it works would require connecting the buyer import, submitting the same synthetic row twice in isolation and checking both totals. Time per entry and correction rates against manual entry would show whether it saved volunteers work.

<details>
<summary>Preview the forms without submitting data</summary>

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://127.0.0.1:8000/addbuyers.html` on localhost. The buyer page and [form gallery](forms.html) opened in Chromium without the earlier chart and date-picker initialization errors. No records were submitted, imported or emailed.

Use fictional data and keep the PHP and email paths inactive during a static preview. The historical database scripts read `RAFFLE_DB_PASSWORD` from the environment. An import test would need a separate disposable database.

</details>
