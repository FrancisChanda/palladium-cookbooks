# Palladium Terminal cookbooks

Worked notebooks that use the [Palladium Terminal](https://palladiumlabs.online) API: Bank of
Zambia statistics, US markets, commodities, the region's peers and big tech's filings, as
pandas DataFrames. Each opens in Google Colab from its badge and runs locally in Jupyter.

| Cookbook | What it does | |
|----------|--------------|---|
| [Getting started](01-getting-started.ipynb) | An API key, listing the tables, fetching one as a DataFrame, and the query options (columns, dates, latest rows, CSV). | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FrancisChanda/palladium-cookbooks/blob/main/01-getting-started.ipynb) |
| [The kwacha against copper](02-kwacha-and-copper.ipynb) | The Bank of Zambia's kwacha rate beside its copper price: rebased, their monthly moves, and a rolling correlation. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FrancisChanda/palladium-cookbooks/blob/main/02-kwacha-and-copper.ipynb) |
| [Zambia's real interest rates](03-real-interest-rates.ipynb) | The policy rate and the 91-day bill yield, less annual inflation: when real rates were positive. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FrancisChanda/palladium-cookbooks/blob/main/03-real-interest-rates.ipynb) |
| [Forecasting a series and its track record](04-forecasting-and-track-record.ipynb) | A forecast with intervals, its backtest, methods ranked against each other, and the dashboards' live track record. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FrancisChanda/palladium-cookbooks/blob/main/04-forecasting-and-track-record.ipynb) |
| [Big tech's AI spending against copper](05-ai-spending-and-copper.ipynb) | Microsoft, Alphabet, Amazon, Meta and Oracle's capital spending (SEC filings) beside the copper price. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FrancisChanda/palladium-cookbooks/blob/main/05-ai-spending-and-copper.ipynb) |
| [Emerging market share prices](06-emerging-market-share-prices.ipynb) | South Africa, China, India, Brazil, Korea, Mexico and Indonesia against the US: returns, worst falls, correlations. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/FrancisChanda/palladium-cookbooks/blob/main/06-emerging-market-share-prices.ipynb) |

## Your API key

The API needs a key: create one free at
[palladiumlabs.online/account](https://palladiumlabs.online/account#api-keys). Each notebook
reads it from the `PALLADIUM_API_KEY` environment variable, then Colab's secrets (the key icon
in Colab's left bar: add `PALLADIUM_API_KEY` and give the notebook access), and asks for it if
neither has it. It's never written into the notebook.

## Running them locally

```bash
pip install jupyterlab -r requirements.txt
export PALLADIUM_API_KEY=pal_...
jupyter lab
```

`PALLADIUM_API_URL` points them at another server (say, `http://localhost:8000` for an API
you run yourself).

The API's reference, with every endpoint and parameter:
[boz-research-api…/docs](https://boz-research-api-783389037943.us-east4.run.app/docs). Try
requests without code in the [API playground](https://palladiumlabs.online/playground).

These notebooks are copied here from the platform's own repository, where they're run against
the API every week; changes made here are overwritten.
The [`executed` branch](https://github.com/FrancisChanda/palladium-cookbooks/tree/executed) has
them as they last ran, outputs and charts included; [palladiumlabs.online/cookbooks](https://palladiumlabs.online/cookbooks)
shows them that way.

## Licence

The notebooks are under the [MIT licence](LICENSE). The data they fetch is the API's, under
the platform's [Terms of Use](https://palladiumlabs.online/terms) and each source's own terms.
