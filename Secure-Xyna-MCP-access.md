# Secure Xyna MCP access in VS Code with HTTPS and a scoped token

Give `john` a way to look up Xyna Factory CLI commands in VS Code without letting the agent run them. The `XfcliMcp` application provides three MCP tools. We'll allow `cli-list` and `cli-help` and leave `cli-execute` out of the token.

HTTPS protects the token in transit. The `McpServerFilter` requires a token and checks each request against its permissions. **Configuring HTTPS alone still allows anonymous requests.**

For a basic example, see [OAS Import with integrated Mcp Server](https://github.com/Xyna-Factory/xyna/wiki/OAS-Import-with-integrated-Mcp-Server). This tutorial uses a dedicated [McpServer](https://github.com/Xyna-Factory/xyna/wiki/Application-McpServer) instead. No OAS applications are needed.

## Phase A: Installation

### 1. Check the prerequisites

Run the administration commands in Bash from the running Xyna Factory's `server` directory. Use a trusted administrative terminal, not the MCP connection you're setting up.

```bash
./xynafactory.sh listapplications -t
```

The example uses these installed applications and their dependencies:

| Application | Example version | Purpose |
| --- | --- | --- |
| Http | 1.5.15 | HTTP trigger with TLS support |
| Json | 1.5.7 | JSON processing |
| ModelContextProtocol | 1.0.0 | MCP types |
| TokenManagement | 1.0.1 | Token issuance, validation and revocation |
| McpServer | 1.1.2 | MCP endpoint and token-aware filter |

Use the versions installed on your factory throughout. Make sure TokenManagement is running. Keep McpServer stopped until configured. You'll import `XfcliMcp` in step 3.

You also need:

- An existing Xyna user named `john`.
- A server private key and certificate chain already in Xyna Key Management. Replace `mcp-tls` below with the keystore name (`./xynafactory.sh listkeystores` must show the keys used).
- Optionally: CA certificate similarily (named `mcp-ca` here).
- A DNS name covered by the certificate (here `xyna.example.org`). The VS Code host must trust the issuing CA and be able to reach TCP port `3000`. Restrict access to intended clients.

### 2. Replace the default HTTP listener with HTTPS

These commands assume the **stock** McpServer instances: trigger `Http` and filter `McpServerFilter`. Undeploying a trigger also removes its attached filter instances. Don't run this on a shared or customized listener.

If McpServer is running, stop it first:

```bash
./xynafactory.sh stopapplication -applicationName McpServer -versionName 1.1.2
```

Remove the plain HTTP listener and deploy the `Http` trigger under the instance name `Https` on the same port:

```bash
./xynafactory.sh undeploytrigger -applicationName McpServer -versionName 1.1.2 \
  -triggerName Http -triggerInstanceName Http

./xynafactory.sh deploytrigger -applicationName McpServer -versionName 1.1.2 \
  -triggerName McpServer -triggerInstanceName Https \
  -startParameters port=3000 https=KEY_MGMT clientauth=none keystorename=mcp-tls
```
(optionally provide custom CA cert via trigger start parameter `trustmanagername=mcp-ca`)

`https=KEY_MGMT` selects the server credentials from Xyna Key Management. `clientauth=none` means clients don't need a TLS client certificate. We'll require a bearer token instead. Leave the filter detached until the provider is available so the filter can register its tools at deployment.

### 3. Connect XfcliMcp and require a token

Replace the archive path with the location of your `XfcliMcp` application. It contains the `XfcliMcpPrimitives` provider. **McpServer requires XfcliMcp**, not the other way around.

```bash
./xynafactory.sh importapplication -filename /tmp/XfcliMcp.1.0.1.app

./xynafactory.sh addruntimecontextdependency \
  -ownerApplicationName McpServer -ownerVersionName 1.1.2 \
  -requirementApplicationName XfcliMcp -requirementVersionName 1.0.1

./xynafactory.sh deployfilter -applicationName McpServer -versionName 1.1.2 \
  -filterName McpServerFilter -filterInstanceName McpServerFilter \
  -triggerInstanceName McpServer \
  -configurationParameter endpoint=/mcp tokenRequired=true tokenClientId=xfcli

./xynafactory.sh startapplication -applicationName McpServer -versionName 1.1.2
```

`tokenRequired` defaults to `false`. Setting it to `true` closes anonymous access. The filter prefixes `xfcli` with `mcpserver:` and registers **`mcpserver:xfcli`** with TokenManagement. Use a different ID for each endpoint that should accept a separate set of tokens. You can have multiple primitives being used by the same McpServer instance (associated trigger & filter instance pair).

**Using a custom CA with VS Code:** If your server certificate chains to a private root CA (see the above `mcp-ca` cert), check that the host running the MCP client trusts that root. See [Network connections in Visual Studio Code: SSL certificates](https://code.visualstudio.com/docs/setup/network#_ssl-certificates). Replace `MyCA` with your CA's name and compare the certificate fingerprint with the one supplied by your administrator.

**Windows (PowerShell)** - check the machine and current user's trusted roots:

```powershell
Get-ChildItem Cert:\LocalMachine\Root, Cert:\CurrentUser\Root |
    Where-Object { $_.Subject -like "*MyCA*" } |
    Format-List Subject, Issuer, Thumbprint, NotAfter
```

**Linux** - check the system trust store using your administrator's copy of the root certificate (expect `MyCA.crt: OK`), then check the user's NSS database using the CA's nickname:

```bash
openssl verify -CApath /etc/ssl/certs MyCA.crt  # Debian/Ubuntu
certutil -L -d "sql:$HOME/.pki/nssdb" -n "MyCA"
```

Before issuing a token, test from the client host **without credentials**:

```bash
curl -i https://xyna.example.org:3000/mcp \
  -H 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"ping"}'
```

Expect **HTTP 401 Unauthorized**. If the request succeeds, stop and check which filter serves `/mcp` and whether `tokenRequired=true` is active. If TLS validation fails, fix the hostname, certificate chain or CA trust. Don't disable certificate verification.

## Phase B: Usage

### 1. Check the registered tools in the Xyna CLI

```bash
./xynafactory.sh listtokenclients
```

Find the following entries in the same client block (excerpt):

```text
Client ID: "mcpserver:xfcli"
Name: MCP server filter
Permission entries:
  all
  grant:protocol
  grant:tool:cli-list
  grant:tool:cli-help
  grant:tool:cli-execute
```

These are available permissions, not permissions already granted. If the client is missing, check TokenManagement and the filter deployment. If the tools are missing, check the runtime context dependency and redeploy the filter after correcting it. Don't substitute `all` for missing grants.

### 2. Issue a short-lived token for john

This example uses GNU `date` to calculate an expiry one hour from now. Alternatively, supply a future UTC timestamp in `YYYY-MM-DDTHH:MM:SSZ` format.

```bash
./xynafactory.sh createtoken -clientid 'mcpserver:xfcli' \
  -ownerName john -purpose 'VS Code CLI help' \
  -expiresAtUtc "$(date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%SZ)" \
  -permissions grant:protocol grant:tool:cli-list grant:tool:cli-help
```

`grant:protocol` permits initialization and discovery, including `tools/list`. The two tool grants allow command lookup and help. Discovery can still show `cli-execute`, but the filter denies calls to it. This restriction applies to this token, not to other ways of accessing the factory.

Keep the **Token ID** for revocation. Deliver the **Raw token (shown once)** to `john` through a secure channel. The owner name records the intended recipient; anyone holding the bearer token can use it. Never paste it into chat, source control or a wiki page.

### 3. Configure and test VS Code

Use **one** of the following formats, depending on which [VS Code MCP configuration](https://code.visualstudio.com/docs/agents/reference/mcp-configuration) manages your server. In both formats, `"type": "http"` selects Streamable HTTP; `https://` in the URL enables TLS.

**Copilot in VS Code:** Supply `XYNA_MCP_TOKEN` through your secret manager to the environment running Copilot. Its value is the raw token without `Bearer `. Open **Chat: Open Customizations > MCP Servers** and use **Global > Copilot Global**. Merge this entry into your personal `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "xyna-help": {
      "type": "http",
      "url": "https://xyna.example.org:3000/mcp",
      "headers": {
        "Authorization": "Bearer ${XYNA_MCP_TOKEN}"
      }
    }
  }
}
```

**Editor-managed VS Code `mcp.json`:** If you use the format from the OAS tutorial, open **MCP: Open User Configuration** and merge the following entries. Start `xyna-help` and enter the raw token only in the masked prompt.

```json
{
  "inputs": [
    {
      "id": "xynaToken",
      "type": "promptString",
      "description": "Xyna MCP bearer token",
      "password": true
    }
  ],
  "servers": {
    "xyna-help": {
      "type": "http",
      "url": "https://xyna.example.org:3000/mcp",
      "headers": {
        "Authorization": "Bearer ${input:xynaToken}"
      }
    }
  }
}
```

Start a new chat with `xyna-help` enabled. Review the requested tool calls before approving them. Try:

> Use xyna-help's cli-list to search for listapplications. Then use cli-help to explain the -t option of listapplications. Do not run the command.

Check the tool calls in the chat, not just the answer. You should see `cli-list` and `cli-help`, and learn that `-t` displays the applications as a table. A client-side tool selection is convenient, but the token policy is what enforces the restriction on the server.

**Clean up:** Revoke the test token from the administrative terminal. Replace `TOKEN_ID` with the ID, not the raw token.

```bash
./xynafactory.sh revoketoken -tokenid 'TOKEN_ID'
```

Reconnect with the revoked token. A new request should now return **HTTP 401**. Remove the saved test credential from the client.

## Optional: Allow one CLI command with exact arguments

Suppose `john` now needs to check the state of McpServer. Instead of granting unrestricted `cli-execute` access, issue a new token that allows just `listapplications -applicationName McpServer`. Keep the lookup and help permissions from the first example.

Use the exact client ID from `listtokenclients`. In Bash, quote the entire rule so the shell preserves the JSON strings and array:

```bash
CLIENT_ID='mcpserver:xfcli'
RULE='rule:all(eq("/method","tools/call"),eq("/params/name","cli-execute"),eq("/params/arguments/command","listapplications"),eq("/params/arguments/args",["-applicationName","McpServer"]))'

./xynafactory.sh createtoken -clientid "$CLIENT_ID" \
  -ownerName john -purpose 'VS Code McpServer status' \
  -expiresAtUtc "$(date -u -d '+1 hour' +%Y-%m-%dT%H:%M:%SZ)" \
  -permissions grant:protocol grant:tool:cli-list grant:tool:cli-help "$RULE"
```

`all(...)` requires all four checks to match the same MCP request. The first two select the method and tool. The last two match the command and the **entire argument array**, including order. To adapt the template, replace `listapplications` and `["-applicationName","McpServer"]` with the command and arguments you want to allow.

**Don't add `grant:tool:cli-execute` alongside the rule.** Separate permission entries are alternatives (OR). The unrestricted grant would allow the call even when the argument check fails.

Reconnect VS Code with the new token and compare these calls:

| `cli-execute` command | `args` | Expected result |
| --- | --- | --- |
| `listapplications` | `["-applicationName","McpServer"]` | Allowed: shows McpServer's state |
| `listapplications` | `[]` | Denied: the application filter is missing |
| `listapplications` | `["-applicationName","McpServer","-t"]` | Denied: even an extra formatting option changes the array |

Revoke the new token after testing, using its own token ID.

> **Tip:** Let your favorite agent draft the syntax for you. Give it the `createtoken` help, the template above and examples of calls that should pass and fail. Review the rule before issuing the token. Never share the raw token with the agent.
