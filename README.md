# vindurax

`Cyber Defense` · `Purple Teaming` · `DFIR`

## Three alerts. Two dashboards. One underlying event.

Three alerts can tell us that three rules fired. How many independent observations do we have?

If all three trace back to the same sign-in record, a fourth alert may add less to the investigation than a single process creation event from the endpoint.

### On evidence

What happened, what was logged, what we detected and what we concluded are four different things.

When the evidence seems to fit, it’s worth asking what else would fit just as well. Which observation would help us tell the two explanations apart? Would our systems even record it?

> A green dashboard is a surprisingly comforting thing. Especially when the log source stopped reporting three days ago.

### On context

A valid account, an approved maintenance window and a PowerShell session on a server. So far, so familiar.

Then someone notices the session started on a workstation that has never been used to manage that server. The change ticket accounts for the timing. Does it account for the source host?

### On purple teaming

Before a test, it helps to agree on what we expect to see, where it should appear and how we’d distinguish it from routine administration.

If the alert never fires, we can work back through the chain. Did the rule evaluate the event? Did the SIEM receive it? Did the endpoint generate it in the first place?

That’s the gap between **configured**, **effective** and **independently verified**.

---

## Repositories

[**Tankmonitor**](https://github.com/vindurax/tankmonitor-ai) is a personal project outside cybersecurity. It checks fuel price recommendations against later observations to see whether waiting would have paid off.

[**Source repositories**](https://github.com/search?q=user%3Avindurax+is%3Apublic+fork%3Afalse&type=repositories) include personal projects and legacy code. [**Forks**](https://github.com/search?q=user%3Avindurax+is%3Apublic+fork%3Aonly&type=repositories) are primarily reference copies of third-party projects. Credit belongs to the upstream authors.

## Reference library

- **Detection engineering** · [Purple teaming and coverage](https://github.com/stars/vindurax/lists/purple-teaming-coverage) · [Detection rules](https://github.com/stars/vindurax/lists/detection-engineering) · [Windows telemetry](https://github.com/stars/vindurax/lists/windows-internals-telemetry)
- **Investigation** · [Threat hunting](https://github.com/stars/vindurax/lists/threat-hunting) · [Digital forensics and incident response](https://github.com/stars/vindurax/lists/digital-forensics-ir) · [Security operations](https://github.com/stars/vindurax/lists/siem-security-operations)
- **Identity and infrastructure** · [Active Directory](https://github.com/stars/vindurax/lists/ad-identity-security) · [Microsoft 365 and Entra ID](https://github.com/stars/vindurax/lists/microsoft-365-entra-id) · [Azure](https://github.com/stars/vindurax/lists/azure-security) · [Linux](https://github.com/stars/vindurax/lists/linux-security-telemetry)
- **Research and learning** · [Security research](https://github.com/stars/vindurax/lists/security-research) · [Threat intelligence](https://github.com/stars/vindurax/lists/threat-intelligence) · [Datasets and labs](https://github.com/stars/vindurax/lists/datasets-labs)
