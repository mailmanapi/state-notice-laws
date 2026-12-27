# State notice laws

Four tables of U.S. state law, one row for each of the 50 states and D.C. Every filled row has the citation, a link to the text we read, and the statute's own words, so you can check it without trusting us.

| Table | What it answers | States with a rule |
| --- | --- | --- |
| [security-deposit-return](data/security-deposit-return.csv) | How long a landlord has to return a deposit or list what they keep | 51. In Kentucky and Tennessee the law gives no number of days |
| [rent-increase-notice](data/rent-increase-notice.csv) | How much written notice comes before a rent increase, or before a monthly rental ends | 24 about the rent, 25 about ending a monthly rental |
| [final-paycheck](data/final-paycheck.csv) | When the last pay is due after being fired and after quitting, and in five states after a layoff or when the business closes | 46 |
| [landlord-repair-duty](data/landlord-repair-duty.csv) | Which law says a landlord keeps a rental fit to live in | 35 |

Each one is there as CSV and as JSON, with the same fields.

## How to read it

- **An empty value means we don't state a rule.** Either the law gives none, or we couldn't confirm one. By itself it doesn't mean the state has no law. Five states have no deadline in the final-paycheck table (Alabama, Florida, Georgia, Mississippi and Ohio) and 16 have an empty repair row for that reason.
- **`days` is never the whole rule.** Read `rule` beside it. Montana's is 30 days, but 10 when there's no damage, no cleaning and nothing unpaid. Louisiana's is one month, so `months` is filled and `days` isn't.
- **`rent-increase-notice` mixes two kinds of law, and `law_covers` tells them apart.** Some states have a law about raising the rent. The others only have one about ending a monthly rental.
- **`tenant_demand` is filled in nine states** whose law names a demand or a notice from the tenant. In Oklahoma the deposit goes to the landlord without a written demand within six months.
- **Cities and counties can have their own rules.** They aren't in here.
- **`source_url` is the state's own site where we could read it there**, and FindLaw's copy where we couldn't. `source_text_dated` gives the date of the copy when it's older than this year.
- **`to_check` says what we couldn't settle**, for example a copy that may not have the latest change. Read it before you rely on a row.

Every row was read on the day in `read_on`. The first read of all four was December 27, 2026.

## Found a mistake?

Open an issue with the state and the section. If the law changed, a link to the new text is enough.

## Where it comes from

We're [MailmanAPI](https://mailmanapi.com), a service that prints and mails letters. Our letter forms name the law of the state somebody picks, so we read them state by state. Three of the tables have a page people can use without a file: [security deposit deadlines](https://mailmanapi.com/security-deposit-deadline), [final paycheck laws](https://mailmanapi.com/final-paycheck-laws) and [rent increase notices](https://mailmanapi.com/rent-increase-notices).

We're a mailing service, not a law firm. This is general information, not a substitute for the advice of an attorney.

## License

[CC BY 4.0](LICENSE). Use it anywhere, also in something you sell. Name MailmanAPI and link to this page or to mailmanapi.com.
