# Illinois Verified Commercial Hair Salons B2B CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Verified B2B Companies v2 Directory** (22,421,683 total rows across global verified commercial B2B company lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Illinois Verified Commercial Hair Salons B2B"
```

## Sample Schema

Columns: `business_name`, `category`, `website`, `domain`, `city`, `region`, `country`, `confidence`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/global-verified-b2b-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
