<p align="center">
  <a href="https://scrapfly.io/blog/posts/how-to-scrape-immoscout24-ch-real-estate-property-data"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="ImmoScout24 Scraper for Python. Property listings in Switzerland." width="100%">
  </picture></a>
</p>

# ImmoScout24 Scraper for Python

Start from a Swiss ImmoScout24 search URL. To check a list of saved properties directly, pass their URLs to `scrape_properties`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-immoscout24-ch-real-estate-property-data) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/immoscout24-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [immoscout24.py](immoscout24.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `scrape_properties` | `urls` | None |
| `scrape_search` | `url`, `scrape_all_pages` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_properties '{"urls": ["URLS"]}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_properties`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "lister": {
        "type": ["object", "null"],
        "properties": {
          "legalName": {"type": ["string", "null"]},
          "website": {
            "type": ["object", "null"],
            "properties": {"value": {"type": ["string", "null"]}}
          },
          "address": {
            "type": ["object", "null"],
            "properties": {
              "locality": {"type": ["string", "null"]},
              "country": {"type": ["string", "null"]},
              "street": {"type": ["string", "null"]},
              "postalCode": {"type": ["string", "null"]}
            }
          }
        }
      },
      "characteristics": {
        "type": ["object", "null"],
        "properties": {
          "numberOfRooms": {"type": ["number", "null"]},
          "yearBuilt": {"type": ["integer", "null"]},
          "floor": {"type": ["integer", "null"]},
          "livingSpace": {"type": ["integer", "null"]}
        }
      }
    }
  }
}
```

<details>
<summary><code>scrape_search</code> · id, listingType, listing, listingCard</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "id": {"type": "string"},
      "listingType": {
        "type": "object",
        "properties": {"type": {"type": "string"}}
      },
      "listing": {
        "type": "object",
        "properties": {
          "address": {"type": "object"},
          "categories": {"type": "array", "items": {"type": "string"}},
          "characteristics": {"type": "object"},
          "id": {"type": "string"},
          "localization": {"type": "object"},
          "meta": {"type": "object"},
          "offerType": {"type": "string"},
          "platforms": {"type": "array", "items": {"type": "string"}},
          "prices": {"type": "object"},
          "valueAddedServices": {"type": "object"}
        }
      },
      "listingCard": {
        "type": "object",
        "properties": {"size": {"type": "string"}}
      },
      "remoteViewing": {"type": "boolean"}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/immoscout24-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
