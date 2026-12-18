[← Faizan Shafi](../README.md) &nbsp; / &nbsp; AI Security

# Eleven passing checks and one extra tool

The triage bot needs to find a Slack channel and post a message there. A second agent belongs to the same organization. What can that second agent do?

In my local copy of the [OpenFGA intent example](https://github.com/openfga/sample-stores/blob/6802b4d859d2773eea72c2315b3a9f027a2893a0/stores/mcp-gateway/multi-tenant-mcp-gateway-intent.fga.yaml#L12-L16), I kept the authorization model and shared relationships unchanged. I fixed the query at `product-announcements` and the channel at `#product-announcements`.

## The assertion I was missing

I checked search and send for the second agent. Both came back false. Then I deliberately gave it access to read the channel and ran the checks again. The answers were still correct for the questions I’d asked.

| Agent | Expected tools | Returned with the extra grant |
| --- | --- | --- |
| `triage-bot` | Search, send | Search, send |
| `assistant` | None | **Read** |

A `Check` asks about a specific object. I added a `ListObjects` assertion for each agent so the test would also catch an unexpected object. This is the second assertion from the proposed sample.

```yaml
- user: agent:assistant
  type: tool
  context:
    query: "product-announcements"
    channel_name: "#product-announcements"
  assertions:
    can_call: []
```

The extra grant failed only the assistant’s list. I repeated the experiment with the bot instead. Only the bot’s list failed. That told me the test could distinguish the two identities.

## A denial can pass for the wrong reason

The sample requires a matching grant **and** membership in the tool’s organization. I gave an agent from Globex a matching grant for Acme’s send tool, then changed one input at a time.

| Case | `caller` | `can_call` |
| --- | --- | --- |
| Matching grant, Globex member | true | false |
| Same grant, Acme member | true | true |
| No grant, Globex member | false | false |

If I only asserted the final denial, accidentally removing the grant would leave the first case green. Checking `caller: true` proves the grant matched before I draw a conclusion about membership.

## Which changes did the tests catch?

I ran seven deliberate changes against three versions of the sample. A change counted only when the predicted assertion failed. All three unchanged versions passed.

| Test suite | Changes caught | What slipped through |
| --- | --- | --- |
| Original five checks | 0 of 7 | All seven changes |
| Eleven checks | 5 of 7 | Extra read access for either agent |
| Eleven checks and two lists | 7 of 7 | None of these seven |

With those changes removed, FGA CLI v0.9.0 passed 398 cases across 54 store files locally.

## Does the next request inherit the grant?

I tried this separately over HTTP against a local OpenFGA server. I held the agent and arguments constant and sent the grant on the middle request only. Search and send both returned **deny → allow → deny**. At four checkpoints, the same nine relationships were still in storage.

I also compared the expected tool sets with individual checks and list results across 80 input combinations, once with caching enabled and once with it disabled. Both runs agreed. These tests cover the local model and the sampled requests. A running gateway still has to authenticate the caller and supply trusted context.

[OpenFGA sample source](https://github.com/openfga/sample-stores/tree/6802b4d859d2773eea72c2315b3a9f027a2893a0/stores/mcp-gateway) · [Back to profile](../README.md)
