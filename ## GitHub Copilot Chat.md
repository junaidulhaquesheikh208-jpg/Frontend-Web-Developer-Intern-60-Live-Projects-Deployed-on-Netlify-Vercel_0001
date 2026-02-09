## GitHub Copilot Chat

- Extension: 0.37.1 (prod)
- VS Code: 1.109.0 (bdd88df003631aaa0bcbe057cb0a940b80a476fa)
- OS: win32 10.0.19045 x64
- GitHub Account: junaidulhaquesheikh208-jpg

## Network

User Settings:
```json
  "http.systemCertificatesNode": false,
  "github.copilot.advanced.debug.useElectronFetcher": true,
  "github.copilot.advanced.debug.useNodeFetcher": false,
  "github.copilot.advanced.debug.useNodeFetchFetcher": true
```

Connecting to https://api.github.com:
- DNS ipv4 Lookup: 20.207.73.85 (8 ms)
- DNS ipv6 Lookup: Error (7 ms): getaddrinfo ENOTFOUND api.github.com
- Proxy URL: None (2 ms)
- Electron fetch (configured): HTTP 200 (84 ms)
- Node.js https: HTTP 200 (210 ms)
- Node.js fetch: HTTP 200 (330 ms)

Connecting to https://api.githubcopilot.com/_ping:
- DNS ipv4 Lookup: 140.82.112.21 (10 ms)
- DNS ipv6 Lookup: Error (7 ms): getaddrinfo ENOTFOUND api.githubcopilot.com
- Proxy URL: None (12 ms)
- Electron fetch (configured): HTTP 200 (648 ms)
- Node.js https: HTTP 200 (603 ms)
- Node.js fetch: HTTP 200 (664 ms)

Connecting to https://copilot-proxy.githubusercontent.com/_ping:
- DNS ipv4 Lookup: 20.250.119.64 (12 ms)
- DNS ipv6 Lookup: Error (7 ms): getaddrinfo ENOTFOUND copilot-proxy.githubusercontent.com
- Proxy URL: None (14 ms)
- Electron fetch (configured): HTTP 200 (370 ms)
- Node.js https: HTTP 200 (417 ms)
- Node.js fetch: HTTP 200 (391 ms)

Connecting to https://mobile.events.data.microsoft.com: HTTP 404 (143 ms)
Connecting to https://dc.services.visualstudio.com: HTTP 404 (684 ms)
Connecting to https://copilot-telemetry.githubusercontent.com/_ping: HTTP 200 (600 ms)
Connecting to https://copilot-telemetry.githubusercontent.com/_ping: HTTP 200 (596 ms)
Connecting to https://default.exp-tas.com: HTTP 400 (387 ms)

Number of system certificates: 27

## Documentation

In corporate networks: [Troubleshooting firewall settings for GitHub Copilot](https://docs.github.com/en/copilot/troubleshooting-github-copilot/troubleshooting-firewall-settings-for-github-copilot).