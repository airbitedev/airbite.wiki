# airbite

`airbite` brings the power of Airbyte to Python with an intuitive, user-friendly API. 
It builds upon the PyAirbyte project and adds additional features.

With only a few lines of code, `airbite` can:

- Read data from sources in either `full refresh` or `incremental refresh` mode (the source must support incremental refresh)
- Write to destinations with multiple write strategies: `append`, `merge`, or `replace`

## Supported Connectors

- Number of sources: 455
- Number of destinations: 23
More are being added regularly

The "friendly API" is heavily typed, so you don't need to refer to any connector documentation separately while coding. This also helps AI tools (like GitHub Copilot) to write correct code, saving you hours of reading.
