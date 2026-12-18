<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/faizan-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/faizan-light.png">
  <img src="assets/faizan-light.png" width="100%" alt="Mohammed Faizan Shafi, Bangalore, India. AI Security, AppSec and IAM.">
</picture>

## <img src="assets/01.png" width="34" alt="01"> &nbsp; AI Security

In a local copy of [OpenFGA’s MCP example](https://github.com/openfga/sample-stores/tree/main/stores/mcp-gateway), I gave the assistant an extra permission. **All 11 checks still passed.**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/grants-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/grants-light.png">
  <img src="assets/grants-light.png" width="100%" alt="The triage bot can search channels and send messages. I deliberately gave the assistant an unexpected read_channel grant.">
</picture>

I’d checked whether the assistant could search or send. I’d never asked what else it could do. So I used `ListObjects` to compare each agent’s full tool list against what I expected. The assistant’s list should have been empty. It contained `read_channel`.

[What the checks missed →](notes/agent-permissions.md)

## <img src="assets/02.png" width="34" alt="02"> &nbsp; AppSec

A single advisory with two weakness IDs could stop an entire scan from importing. I chose `CWE-94,CWE-77` for the Yarn test because **the order matters**. Sorting the IDs would quietly make `77` the primary classification.

My local patch for [DefectDojo #17230](https://github.com/DefectDojo/django-DefectDojo/issues/17230) preserves the order in npm v6 and Yarn Classic reports. Both regression tests failed before the fix. All 62 selected Django tests passed afterward.

[What changed on the second scan →](notes/report-imports.md)

## <img src="assets/03.png" width="34" alt="03"> &nbsp; IAM

**Outlook works on a Mac. Why does the same mailbox fail to open in a browser?**

I work with Microsoft Entra ID, single sign-on and role-based access. I’d start by comparing the two sign-ins and the Conditional Access policies that applied. Did the browser present a device ID? If it did, what compliance state did Entra see?

[Compare the two sign-ins →](notes/sign-in-events.md)

---

<details>
<summary>Earlier work in Java, React and Python</summary>

I built a pizza ordering app with a [Spring Boot API](https://github.com/faizan7423/PizzaAppBackend) and [React frontend](https://github.com/faizan7423/PizzaAppFrontend). I also used Python to explore [Glassdoor job listings](https://github.com/faizan7423/Glassdoor-Exploratory-Data-Analysis) and collect [IMDb series data](https://github.com/faizan7423/Webscraping).

</details>

[LinkedIn](https://www.linkedin.com/in/mohammed-faizan-shafi-90394b221/) &nbsp;·&nbsp; [Medium](https://medium.com/@mdfaizan5262426) &nbsp;·&nbsp; [Twitter](https://twitter.com/mdfaizan_shafi) &nbsp;·&nbsp; [Email](mailto:mdfaizan5262426@gmail.com)
