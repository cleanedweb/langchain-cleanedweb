# Changelog

## 0.2.0 - 2026-12-17

- New tool `CleanedWebApiFilters` (`cleanedweb_api_filters`): reads an endpoint's category filters (keys, kinds, allowed values, ranges, dependencies) so the agent can pass `input={"filters": ...}` to `cleanedweb_run_api`. Free. A refusal surfaces the valid keys or nearest values.
- New tool `CleanedWebRunChanges` (`cleanedweb_run_changes`): what is new, changed or removed in a finished run since an earlier run of the same API; answers `baseline: true` when there is no earlier run.
- `CleanedWebToolkit` returns both new tools (`read_only=True` still leaves out only the run tool). `cleanedweb_run_api`'s description now mentions filters and the `run_id` it returns.
- Requires `cleanedweb>=0.4.0` (was `>=0.1.0`).
- README: the example catalog link now points to the live Craigslist Listings API (the Craigslist Job Listings API was withdrawn).
- Python 3.10 (end of life) is no longer supported: `requires-python` is now `>=3.11`.

## 0.1.0 - 2026-11-20

- `CleanedWebFindAPI`, `CleanedWebGetAPI`, `CleanedWebRunAPI` tools and `CleanedWebToolkit`.
