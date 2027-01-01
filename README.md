# Reclaim MCP Server submission to Docker’s MCP Registry

On 6 January 2026, I submitted my [Reclaim MCP Server](https://github.com/universalamateur/reclaim-mcp-server) to Docker’s MCP Registry in [pull request #927](https://github.com/docker/mcp-registry/pull/927). Docker archived the [upstream repository](https://github.com/docker/mcp-registry) on 16 December 2026 with my pull request still open and unmerged.

## What I submitted

I keep this fork so you can see exactly what I proposed. The two files are on the submission branch, separate from `main`.

- [server.yaml](https://github.com/universalamateur/mcp-registry/blob/28a03b3c9a1470deb16e77a200cc8c0c28d7e990/servers/reclaim-mcp-server/server.yaml) identifies the container image and the source commit I used.
- [tools.json](https://github.com/universalamateur/mcp-registry/blob/28a03b3c9a1470deb16e77a200cc8c0c28d7e990/servers/reclaim-mcp-server/tools.json) lists the 32 tools available in the standard profile at the time of submission, including checking calendar availability, starting a focus session and getting a weekly summary.

## Using the server today

For installation and setup, see [Try it locally](https://github.com/universalamateur/reclaim-mcp-server#try-it-locally) in the maintained server’s README. I also registered [version 0.11.0 in the MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.universalamateur%2Freclaim-mcp-server/versions/0.11.0). That listing is independent of the Docker submission.

## Attribution

Docker’s registry code and [original contribution guide](https://github.com/docker/mcp-registry/blob/main/CONTRIBUTING.md) are preserved here under the [MIT License](LICENSE), copyright © 2025 Docker.
