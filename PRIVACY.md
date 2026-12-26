# Privacy

This plugin connects your AI app to one hosted, keyless remote MCP server, `https://slaterule.com/mcp`. It installs and starts nothing on your machine, and it needs no account, sign-up, or API key.

## What leaves your machine

- **Tool calls:** when the agent calls a tool, your MCP client sends a JSON-RPC request over HTTPS to `https://slaterule.com/mcp`, carrying the domain, URL, or repository you (or the agent on your behalf) passed. The server marks these requests as coming from the remote MCP endpoint.
- **What the server does:** SlateRule runs the requested check against the matching public SlateRule service (SlateRule hub, DMARCPulse, EAAPulse, ScriptVouch, SignetRoom, VeriSBOM, BreachRate, URLTruth, or Proofwyn) and returns the result to your client.

Those requests are handled under the [SlateRule privacy policy](https://slaterule.com/privacy). Like any web request, they expose standard connection data such as your IP address to the receiving server and its hosting provider.

The plugin does not ask for credentials, and it does not read your files. Your AI app (Grok Bot, Grok Build, or Cursor) handles prompts and tool results under its own privacy terms.

Do not pass private URLs, internal hostnames, or confidential repository names to these tools unless you are comfortable sending them to the public SlateRule server.

Questions: email SlateRule Support at [support@slaterule.com](mailto:support@slaterule.com) or see [slaterule.com](https://slaterule.com).
