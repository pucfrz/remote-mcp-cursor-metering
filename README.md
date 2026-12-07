# Remote MCP server for Cursor: what goes in mcp.json, why it works on your laptop but not in cloud agents, and how a metered endpoint adds up

A remote MCP server goes into Cursor as a `url` entry, not a `command`. With treg you also need a Bearer token in a `headers` block, because its MCP endpoint authenticates with a token rather than through Cursor's OAuth flow. Billing runs off a prepaid balance at each upstream provider's own rate, and any call made with your team's own provider key is not metered at all.

That last part decides most purchases. If you already pay for a data provider, treg turns one token into access to 4,200+ catalogued provider endpoints instead of a shelf of separate API keys. If you don't, you're buying metered access, and the question worth answering is how to stop an agent from spending more than you intended.

> Cursor users who want a hosted endpoint covering many data providers behind one credential: treg is pay-as-you-go from a prepaid balance, a new verified account gets $1.00 of credit once, and calls made with your own provider keys cost nothing. 👉 [Set up the treg MCP endpoint](https://go.treg.to/frvps)

## What treg charges for, and what it doesn't

There is no plan ladder here, so there's nothing to compare tier by tier. What varies is which provider endpoint you call and whose credential pays for it.

| Access path | Whose credential | How it's billed | Start |
| --- | --- | --- | --- |
| Any catalogued provider endpoint through `/call/` | Your team's key for that provider | Not metered | [Connect with your own provider key](https://go.treg.to/frvps) |
| The same endpoints, served on treg's key | treg | Metered against your prepaid balance at the provider's own rate | [Open a treg account and add credit](https://go.treg.to/frvps) |
| Catalog routes (`/catalog/search`, `/catalog/platforms`) | None | Free, no token needed | [Read the treg MCP docs](https://go.treg.to/frvps) |

Two things follow from that table. A team that already holds provider contracts can wire treg in without adding a line item, because the call routes through on their key. A team without them is buying small, variable amounts of data access, which is cheap per task and easy to lose track of across a long agent session.

## The config file

Cursor reads two locations. The global `~/.cursor/mcp.json` makes a server available in every project; `.cursor/mcp.json` inside a repository scopes it to that repository. The project file is usually committed, and that fact alone should decide where your token lives.

json
{
  "mcpServers": {
    "treg": {
      "url": "https://treg.to/mcp",
      "headers": {
        "Authorization": "Bearer ${env:TREG_TOKEN}"
      }
    }
  }
}


Cursor resolves `${env:NAME}` inside `command`, `args`, `env`, `url` and `headers`, and also understands `${userHome}` and `${workspaceFolder}`. Referencing the token by variable name is what lets the file sit in git without leaking anything.

The variable has to exist in the environment Cursor itself was launched from. Exporting it in a terminal and then starting Cursor from the Dock icon is the classic way to get a `401` while the header block looks perfectly correct. If Cursor inherits a different shell profile than the one you tested in, the variable simply isn't there when the request goes out.

No `auth` block is needed. That block exists for servers that only accept pre-registered clients and requires a `CLIENT_ID`, with `CLIENT_SECRET` and `scopes` optional; without `scopes`, Cursor reads them from the authorization server's metadata. These are rare. A census of 169 real servers that ask for credentials, run on 9 October 2026, found 162 offering Dynamic Client Registration, 33 accepting Client ID Metadata Documents, and only 6 offering neither. A Bearer-token server sidesteps all of it: no OAuth flow starts, and there is no redirect address to register.

## Two tokens, and the one that gets forwarded

treg uses different headers for different surfaces, and mixing them up is the expensive mistake.

REST calls carry `X-Treg-Token`. `Authorization: Bearer` authenticates only the MCP endpoint; REST ignores it and returns `401 not authenticated`. The reverse error is worse. `/call/` relays `Authorization` to the upstream provider like any other header, so a treg token placed there travels to a third party. Keep the token in `X-Treg-Token` for REST, in `Authorization` for the MCP endpoint, and nowhere else.

To check the endpoint is alive before blaming Cursor:

bash
curl -sS https://treg.to/mcp \
  -H "Authorization: Bearer $TREG_TOKEN" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'


`Accept` must list both `application/json` and `text/event-stream`; Streamable HTTP negotiates on that. An empty tool list here means the problem is upstream of Cursor, usually the token.

## How the balance actually gets spent

A new verified account receives $1.00 of credit, once. treg's own walkthrough of a nine-step keyword workflow reports that steps 1 through 9 cost $0.42, and the example prompt it hands to Claude carries a line reading `Cap $0.50`. Both numbers land in the same range: cents per task, not dollars.

Three things determine your total, and only the first is fixed:

1. Whether your team already holds a key for the provider you're calling. If it does, that call isn't metered.
2. Which endpoint you pick. `/catalog/platforms/{slug}` lists providers that do the same job side by side with measured success rate, speed and price, and the choice stays yours, because treg compares but does not route between providers or fail over.
3. How many times the agent calls. Agents retry, loop and fan out in ways people don't, which is why a per-task budget written into the instruction is worth more than reviewing a statement later.

## Works on your laptop, dies in a cloud agent

Cursor's desktop app sends requests from your machine. Cursor on the web and its cloud agents send them from Cursor's machines. You can see the split in the two OAuth redirect addresses Cursor asks you to register: one is a `localhost` callback for the desktop app, the other sits on `cursor.com` for web and agents.

That divides every MCP server into two groups. Servers reachable only from you, meaning `localhost`, a host on your VPN, a staging box behind a firewall, work in the desktop app and cannot work in a cloud agent at all, because the agent has no route to them. Servers reachable from the public internet work in both, provided nothing in front of them turns away requests that don't originate locally.

"It works in Cursor" therefore proves less than it sounds. If a teammate or an agent is going to use the server, check it from outside your network first. A hosted endpoint like treg's sits in the second group by construction.

The same logic covers SSH. When you connect to a remote machine over SSH, MCP servers run on that remote host, and both the startup command and the network requests originate there. To keep credentials local you can run the server locally as HTTP and open a tunnel (ngrok, cloudflared, or an SSH reverse tunnel) that the remote `mcp.json` points at, switch to a local workspace, or use a remote server that supports OAuth and acquire the token locally. A hosted URL server removes the question.

## Which protocol revision the server speaks

The 2026-07-28 revision made MCP stateless. The `initialize` handshake is gone, protocol-level sessions and the `Mcp-Session-Id` header are gone, the standalone `GET` stream is gone, and SSE resumability via `Last-Event-ID` is gone. Long-lived change notifications now use a `subscriptions/listen` request.

Most desktop hosts still speak the 2025-11-25 era. In the compatibility matrix, old client against new server is the only cell that fails outright. A dual-era client such as `mcp-remote --protocol auto` bridges it, but confirm which revision the server supports before reaching for one rather than assuming.

SSE-only endpoints are deprecated; the spec asks for Streamable HTTP at `/mcp`. Pointing `url` at a documentation page instead of the actual endpoint path is the single most common reason a server shows up with an error or no tools at all.

## When it won't connect

| What you see | Usual cause | Fix |
| --- | --- | --- |
| Error, or no tools listed | Wrong URL, often the docs page instead of the endpoint | Use the exact endpoint path, normally `/mcp` |
| `401` with a key in `headers` | The variable is unset in the environment Cursor runs in | Set it where Cursor starts, and check the name matches `${env:NAME}` exactly |
| Sign-in fails with a registration error | Server only takes pre-registered clients | Add an `auth` block with `CLIENT_ID` |
| Sign-in fails on the redirect | Redirect URL not registered | Register the desktop or the web callback, whichever you're using |
| Works in the app, not in a cloud agent | Server reachable only from your network | Give it a public address, or use the desktop app |
| Some tools seem ignored | Too many tools enabled across all servers | Cursor warns past 40 tools in total; disable some |

That last row is worth planning for. A server exposing one tool per endpoint on a large API burns the model's context window before the user has typed anything. Grouping, filtering or searching tools is the standard answer, which is why the catalog search is organised by what you want to do rather than by vendor.

## Who should not buy this

Skip treg if the only thing you need is a single vendor-hosted connector that already signs in with OAuth and exposes one or two tools. You'd be adding a balance to monitor in exchange for coverage you don't use, and Cursor handles that OAuth flow by itself.

Skip it if your data has to stay on a network you control. A hosted endpoint is reachable from the internet, and anything behind your VPN works on the desktop and nowhere else.

And if nobody on the team holds a provider key, run a real task before committing a large top-up. A single workflow gives you a much better number than any estimate.

## Picking, in one line each

You already pay for one or more data providers: use the own-key path, which isn't metered, and treat treg as a credential broker. You want to compare providers on price and success rate before committing: use the metered path and read the platform comparison first. You're wiring this into cloud agents or a shared repo: hosted endpoint plus `${env:TREG_TOKEN}` in the startup environment, and nothing else in the file.

Before you top up, check two things. The current rate of the specific provider endpoint you plan to call, since that's what sets the per-call cost, and which shell environment Cursor launches from, since that's what decides whether the token is visible at all. Neither is visible from the pricing summary alone.

👉 [Start with the treg MCP endpoint for Cursor](https://go.treg.to/frvps)
