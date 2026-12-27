<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/faizan-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/faizan-light.png">
  <img src="assets/faizan-light.png" width="100%" alt="Mohammed Faizan Shafi, Bangalore, India. AI Security, AppSec and IAM.">
</picture>

## <img src="assets/01.png" width="34" alt="01"> &nbsp; AI Security

**If I approve an AI agent sending a message to one channel, what happens when it changes the destination?**

I build authorization controls for agents that call tools through the Model Context Protocol (MCP). I check the identity behind the request, the tool, and the arguments the user approved. If the destination changes, the agent needs fresh authorization before the tool runs.

| The user approves a message to `#support` | Decision |
| --- | --- |
| The same agent sends the approved message to `#support` | Allow once |
| The agent switches to `#general` | Require fresh approval |
| A second agent tries to reuse the approval | Deny |

## <img src="assets/02.png" width="34" alt="02"> &nbsp; AppSec

**Which critical findings appeared since the last scan?**

I automate vulnerability reporting and review the libraries, plugins and extensions teams want to add to their applications. When I compare scans, I look at the affected component, its version and where it runs. A flat finding count can hide a new issue if another one closed in the same release.

## <img src="assets/03.png" width="34" alt="03"> &nbsp; IAM

**Outlook works on a Mac. Why does the same mailbox fail to open in a browser?**

I manage single sign-on, privileged access and Conditional Access in Microsoft Entra ID. For this case, I’d check whether Outlook reused an existing session. Then I’d compare fresh sign-ins to see which device details reached Entra and which policy decided the outcome.

[Compare the two sign-ins →](notes/sign-in-events.md)

---

<details>
<summary>Earlier work in Java, React and Python</summary>

I built a pizza ordering app with a [Spring Boot API](https://github.com/faizan7423/PizzaAppBackend) and [React frontend](https://github.com/faizan7423/PizzaAppFrontend). I also used Python to explore [Glassdoor job listings](https://github.com/faizan7423/Glassdoor-Exploratory-Data-Analysis) and collect [IMDb series data](https://github.com/faizan7423/Webscraping).

</details>

[LinkedIn](https://www.linkedin.com/in/mohammed-faizan-shafi-90394b221/) &nbsp;·&nbsp; [Medium](https://medium.com/@mdfaizan5262426) &nbsp;·&nbsp; [Twitter](https://twitter.com/mdfaizan_shafi) &nbsp;·&nbsp; [Email](mailto:mdfaizan5262426@gmail.com)
