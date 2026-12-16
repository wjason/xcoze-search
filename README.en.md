# xcoze search

[简体中文](README.md) | **English**

[![Tests](https://github.com/wjason/xcoze-search/actions/workflows/test.yml/badge.svg)](https://github.com/wjason/xcoze-search/actions/workflows/test.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**xcoze search is a research search component for AI Agents: choose sources, find material, read originals and retain verifiable evidence.**

It brings together public information sources and search services across the web, news, policy, research papers, open-source projects, and public data. Agents can choose suitable sources for a question, find information, read original pages, and provide source links.

Free search is available after installation. You can also connect search services of your choice and change how searches are performed.

[Install](#install) · [Usage](#usage) · [Supported sources](#supported-sources) · [Configure API keys](#configure-api-keys) · [Contributing](#contributing)

## Install

### Ask your Agent

Send this message to your Agent:

```text
Please install this Skill: https://github.com/wjason/xcoze-search
```

Follow its installation instructions. If the Skill is not recognized afterward, reload the Agent or start a new session, then try:

```text
Use xcoze search to find microsoft/markitdown on GitHub. Tell me what it does and give me the repository link.
```

You need an Agent that supports Skills and can run local scripts, plus Python 3.10 or newer. The base features use only the Python standard library. Installation and public-source searches do not require an API key.

### Install with the Skills CLI

If Node.js is installed, you can also use the Skills CLI:

```bash
npx skills add wjason/xcoze-search --skill xcoze-search
```

Follow the prompts to choose which Agent to install it for.

Alternatively, download the Skill package from [GitHub Releases](https://github.com/wjason/xcoze-search/releases). See the [installation guide](INSTALL.en.md) for details.

## Usage

Once installed, ask your Agent a question, for example:

```text
Find official announcements about offshore wind policy from the past week. Include publication dates and links to the original sources.
```

```text
Check the official Python asyncio documentation and explain how TaskGroup handles exceptions. Include the documentation link.
```

```text
Find open-source industrial vision projects on GitHub and compare their purposes, licenses, and deployment requirements.
```

The Agent selects a suitable search or reading method for the task. You can also say “use xcoze search” or specify a source for a particular request.

Energy research example:

```text
Find Guangdong energy storage procurement and construction tenders from the past month. Distinguish tender, award and correction notices and link to the originals.
```

### From sources to evidence

Use search to locate a link. For explanations, comparisons and fact checks, the Agent can search and read originals within one budget, returning cited passages and gaps. Adapted official sites use direct reading; public trading directories lead to their published body links. Duplicate documents are grouped; unknown dates and unread material remain explicit.

```text
Read the TaskGroup official original and explain what happens to other tasks when one task fails. Cite the supporting passages.
```

[Research workflow and budgets](references/research.en.md) · [Action-level support status](references/source-status.en.md)

### Search preferences

The default is **Smart**: use keyless sources when no key is configured; when keys are configured and enabled, prioritize search quality while also using appropriate public sources.

| What you want | What to tell your Agent |
|---|---|
| Always use keyless sources | Set xcoze search to free mode for future searches. |
| Try keyless sources first, then configured services if needed | Set xcoze search to balanced mode. |
| Restore the default | Reset xcoze search preferences to Smart and keep my keys. |
| Choose a source for one request | Use DeepSeek for this search: … |
| Use keyless sources for one request | Use free mode for this search: … |

A preference for future searches is saved; a request for “this search” applies only once. Free mode does not call services that require your API key. Configure a service before selecting it.

Research can read necessary linked PDFs and complete published examples within the same task budget. PDF evidence includes page numbers; notices, attachments and example pages retain their relationship.

## Supported sources

For official documentation, the Agent can search Python, pandas, SQLAlchemy, Kubernetes and Rust indexes directly, or use Go and MDN site search. Keyless web search starts with Parallel, with Exa and public HTML fallbacks. 360 HTML runs without a browser. See [documentation search](references/documentation.en.md).

| Category | Count | Sources |
|---|---:|---|
| General web search | 5 | Parallel Search MCP, Exa MCP, 360 HTML, Bing RSS, DuckDuckGo HTML |
| Official documentation | 7 | Python, pandas, SQLAlchemy, MDN Web Docs, Kubernetes, Go, Rust |
| Page reading | 3 | Native official-site reading, Jina Reader, Exa MCP |
| Open-source projects, packages and models | 8 | GitHub, GitLab.com, npm, crates.io, PyPI, Packagist, NuGet, Hugging Face |
| Research | 5 | arXiv, Crossref, Europe PMC, DataCite, Zenodo |
| Encyclopedias, knowledge and Q&A | 3 | Wikipedia, Wikidata, Stack Exchange |
| Books | 1 | Open Library |
| Community content | 4 | Hacker News, Python community forum, Rust community forum, V2EX |
| News | 3 | China News Service, BBC, Xinhua |
| Government policy | 5 | gov.cn, NDRC, MIIT, MOFCOM, U.S. Federal Register |
| China statistics and energy | 3 | National Bureau of Statistics, National Energy Administration, People’s Bank of China |
| Environment and emergencies | 2 | MEE, Ministry of Emergency Management |
| Procurement and trading | 3 | China Government Procurement, National Public Resource Trading Platform, China Southern Power Grid notices |
| Securities disclosures | 1 | CNINFO |
| Securities regulation | 1 | China Securities Regulatory Commission |
| China research and geology | 2 | Chinese Academy of Sciences, China Geological Survey |
| Open-data updates | 1 | DATA.GOV.HK |
| Space media | 1 | NASA Image and Video Library |
| International statistics | 1 | World Bank |
| Earthquakes | 1 | USGS |
| Community trends | 3 | Zhihu, Bilibili, V2EX |
| Platform-scoped search | 9 | Zhihu, Xiaohongshu, Weibo, YouTube, Bilibili, Reddit, X, V2EX, Douban |
| China public indexes | 13 | National Data, National Meteorological Information Center, China Weather, SSE, SZSE, BSE, National Standards, National Laws, CNSA, Science Data Bank, CENC, NMEFC, Hong Kong Observatory |
| Configurable APIs | 6 | DeepSeek, Tencent Yuanbao, Tavily, Exa, Brave Search, Bocha |
| Optional browser search | 3 | 360 Search, Bing, Google |

Counts describe the sources or platforms listed in each category. A source can appear in more than one category, so the counts should not be added into a total of unique sources. Platform-scoped searches use public web indexes. News is counted by publisher; China News Service provides two feeds and Xinhua uses its homepage. China public indexes scope searches to each website; coverage and freshness depend on the search engine’s index. Browser search requires additional local tools.

For energy research, search NEA published documents and statistical releases. Procurement research can filter public trading notices by province, dates and notice stage, or use Southern Grid website keyword search. CCGP itself remains limited to recent homepage notices. See [energy and procurement search](references/industry-search.en.md).

[View all sources and capabilities →](references/sources.en.md) · [Support status and planned sources](references/source-status.en.md)

## Search evaluation

The latest [33-case research evaluation](evaluations/reports/2026-11-22-followups.en.md) checks whether returned passages answer each question: mechanisms, conditions, numbers, units and deadlines. Retrieval and literal coverage remain separate from manual answer-support review.

The benchmark now includes 100 questions with criteria for checking relevance, source identity and dates.

In the November 9, 2026 free baseline, all 100 questions returned candidates. Among 99 questions with expected domains, 97 found one in the top five. The median retrieval time was 966 ms.

[100-question set](evaluations/agent-search-cases-v3.en.json) · [How to run](https://github.com/wjason/xcoze-search/blob/main/evaluations/README.en.md#agent-search-question-set) · [100-question baseline and retest](evaluations/reports/2026-11-09-100-question-baseline.en.md) · [Verified 20-question report](evaluations/reports/2026-11-09-agent-search.en.md)

[100-question comparison with Exa disabled](evaluations/reports/2026-11-10-parallel-no-exa.en.md) · [Earlier Exa outage test](evaluations/reports/2026-11-09-exa-outage.en.md)

[Latest keyless documentation and 100-question no-Exa checks](evaluations/reports/2026-11-16-keyless-search.en.md): includes observed quota limits, CAPTCHA restrictions and unresolved queries.

[Kubernetes, Go, Rust and Chinese site-search checks](evaluations/reports/2026-11-16-native-search.en.md) include a 100-question run with both Exa and Parallel disabled.

[Energy and procurement live checks](evaluations/reports/2026-11-16-energy-procurement.en.md) cover 27 real questions with Exa, Parallel and keyed services disabled, with original-page checks and access limitations retained.

## Updating

Tell your Agent:

```text
Check and update xcoze search while preserving my keys and search preferences.
```

Updates verify packages and back up the previous installation. Failures retain the installed copy, and configuration remains separate. Historical evaluation data stays in the repository and source archive. See [version checks, offline updates and restore](INSTALL.en.md#upgrade-and-uninstall).

## Configure API keys

You can search without a key. To add a service, tell your Agent:

```text
Help me configure DeepSeek search for xcoze search.
```

The Agent provides the official link for obtaining a key. Once you are ready, enter it in the local masked-input window. **Do not send keys in chat.** If no graphical desktop is available, use hidden terminal input or an environment variable instead; see [setup and troubleshooting](references/setup.en.md).

Keys are stored in a permission-protected local configuration file as plaintext. Environment variables take precedence for the same service. Key verification makes a real search request and may incur a charge. Yuanbao requires its search service key; Tencent Cloud SecretId/SecretKey cannot be used in its place.

## Privacy and use

Queries and page URLs are sent to the search or reading services used for the request. Keyless use still requires a network connection. Avoid submitting sensitive information or URLs containing access credentials. API keys are used only in requests to their corresponding services.

Search results can be outdated, incomplete, or inaccurate. Check original sources for important information, including publication dates and applicability.

## Development and documentation

Run offline tests from the repository:

```bash
python3 -m unittest discover -s tests -v
```

See the [provider reference](references/providers.en.md), [Agent instructions](SKILL.en.md), [roadmap](TODO.en.md), and [changelog](CHANGELOG.en.md). To run commands manually, use `python3 scripts/xcoze_search.py --help` from the repository.

## Contributing

Issues and pull requests are welcome, whether they improve documentation, fix a bug, or add a search source. For source suggestions, please include the API documentation and the capabilities you would like to see. Remove keys and other sensitive information from bug reports.

Please read the [contribution guide](CONTRIBUTING.en.md) before contributing.

## References and acknowledgments

Thank you to the projects and services that helped shape xcoze search:

- [Agent Reach](https://github.com/Panniantong/Agent-Reach), for ideas on organizing platform capabilities and search and reading workflows.
- [DDGS](https://github.com/deedy5/ddgs) and [open-webSearch](https://github.com/Aas-ee/open-webSearch), for reference designs around public search endpoints and multiple sources.
- [LiteLLM](https://github.com/BerriAI/litellm), [OpenRouter](https://openrouter.ai/), and [Tavily Skills](https://github.com/tavily-ai/skills), for ideas on unified interfaces and Agent search workflows.
- [agent-browser](https://github.com/vercel-labs/agent-browser), which supports the optional local browser search.
- [Sphinx](https://www.sphinx-doc.org/) and [MDN](https://hacks.mozilla.org/2021/03/how-mdns-site-search-works/), for their public documentation indexes and site-search design. The adapters are independently implemented.
- The maintainers of the search services and public data sources for their interfaces and documentation, and everyone who has contributed or shared feedback.

These projects have their own licenses; third-party content and APIs are subject to their respective terms. See the [search service research](references/search-services.en.md) and [provider reference](references/providers.en.md) for details.

## License

This project is distributed under the [MIT License](LICENSE). xcoze search is independently maintained by its community and is not an official product of the search service providers listed above.
