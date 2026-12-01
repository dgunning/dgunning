I'm Dwight Gunning. I created **[EdgarTools](https://github.com/dgunning/edgartools)**, the open-source Python library for SEC EDGAR filings, and I'm building **[edgar.tools](https://www.edgar.tools/?utm_source=github&utm_campaign=profile)**, the hosted version for analysts and AI agents. Before that I spent 20 years writing software for capital markets.

### EdgarTools

Any SEC filing as financial statements, clean text and DataFrames in a few lines of Python. No API key, MIT-licensed, every filing since 1993.

<p>
  <a href="https://github.com/dgunning/edgartools"><img src="https://img.shields.io/github/stars/dgunning/edgartools?style=flat&label=stars" alt="GitHub stars"></a>
  <a href="https://pypi.org/project/edgartools"><img src="https://img.shields.io/pypi/v/edgartools.svg" alt="PyPI version"></a>
  <a href="https://pepy.tech/project/edgartools"><img src="https://static.pepy.tech/badge/edgartools/month" alt="Monthly downloads"></a>
</p>

```python
from edgar import Company, set_identity

set_identity("your.name@example.com")
Company("NVDA").income_statement(periods=5)
```

<a href="https://github.com/dgunning/edgartools">
  <img src="https://raw.githubusercontent.com/dgunning/edgartools/main/docs/images/edgartools-demo.gif" alt="EdgarTools rendering SEC filing data in the terminal" width="720">
</a>

[Docs](https://edgartools.readthedocs.io/en/latest/) · [Cheat sheet](https://edgartools.readthedocs.io/en/latest/quick-guide/) · [Sponsor the project](https://github.com/sponsors/dgunning)

### edgar.tools

Ask Claude, ChatGPT or Cursor about any company on EDGAR and get the answer from its latest filing, with the link to check it. It is an MCP server that reads the SEC record directly, [benchmarked 10–20× cheaper than web search](https://www.edgar.tools/mcp/benchmark?utm_source=github&utm_campaign=profile&utm_content=benchmark). There is a free tier.

Connect your client to `https://app.edgar.tools/mcp` ([setup guide](https://app.edgar.tools/docs/mcp/setup?utm_source=github&utm_campaign=profile&utm_content=setup)).

[MCP server](https://www.edgar.tools/mcp?utm_source=github&utm_campaign=profile&utm_content=mcp) · [Datasets in Parquet and DuckDB](https://www.edgar.tools/data?utm_source=github&utm_campaign=profile&utm_content=data) · [Pricing](https://app.edgar.tools/pricing?utm_source=github&utm_campaign=profile&utm_content=pricing)

I'm a [Claude Certified Architect – Professional](https://www.credly.com/badges/6232a066-2bc9-49ba-9de8-bdd3a4c47707/public_url).

### Writing and talks

- [edgartools.io](https://www.edgartools.io): notes on the library and working with SEC data in Python
- [edgar.tools/blog](https://www.edgar.tools/blog): filings research and the product
- [Stack to Street podcast](https://www.stacktostreet.com/episodes/edgartools/): "EdgarTools: AI That Cites the SEC Filing"

### Contact

Based in Toronto. Find me on [LinkedIn](https://www.linkedin.com/in/dwight-gunning/).
