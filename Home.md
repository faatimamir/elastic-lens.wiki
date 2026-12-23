Welcome to the elastic-lens wiki!
# Elastic Lens

Welcome to the Elastic Lens documentation.

Elastic Lens is a Python toolkit and web dashboard for exploring and managing Elasticsearch clusters. It provides a graphical interface for common Elasticsearch operations and a Python package for integrating Elasticsearch functionality into your own applications.

## What you can do with Elastic Lens

- **Monitor clusters:** View cluster health, nodes, shard allocation, storage, and indexing and search activity.
- **Manage indices:** Browse indices, inspect mappings, view settings, and delete indices.
- **Explore documents:** Search, filter, sort, paginate, create, replace, and delete documents.
- **Run aggregations:** Analyze Elasticsearch data using supported aggregation types.
- **Connect multiple clusters:** Save connection profiles and switch between Elasticsearch environments.
- **Use the Python package:** Access Elastic Lens functionality from Python applications.

## Quick start

Install the dashboard dependencies:

```bash
pip install "elastic-lens[dashboard]"
```

Start the dashboard:

```bash
elastic-lens serve
```

Open the following address in your browser:

```text
http://127.0.0.1:8000
```

For installation options and configuration details, see the [Installation and quick start](Installation-and-quick-start) page.

## Documentation

- [Installation and quick start](Installation-and-quick-start)
- [Configuration](Configuration)
- [Dashboard guide](Dashboard-guide)
- [Cluster and index management](Cluster-and-index-management)
- [Document search and management](Document-search-and-management)
- [Aggregations](Aggregations)
- [Python API reference](Python-API-reference)
- [Troubleshooting](Troubleshooting)
- [Roadmap](Roadmap)

## Project links

- **GitHub repository:** https://github.com/faatimamir/elastic-lens
- **PyPI package:** https://pypi.org/project/elastic-lens/
- **Releases:** https://github.com/faatimamir/elastic-lens/releases

## Contributing

Contributions, bug reports, feature suggestions, and documentation improvements are welcome.

Please use the GitHub repository to report issues or propose changes.

## Security note

Elastic Lens does not include built-in user authentication or role-based access control. Keep the dashboard bound to localhost or run it behind an appropriately secured network and authentication layer. Do not expose it directly to the public internet.