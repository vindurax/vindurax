# vindurax

**When three tools agree, I want to know whether they all read the same event.**

I’m interested in how much a security team can actually infer from the evidence it collects. My focus is Windows and identity security across Active Directory, Microsoft Entra ID and Azure.

## How I approach an investigation

Suppose a dashboard, a detection rule and an incident report all point to the same sign-in. I’d trace each claim back to its source. If all three rely on one record, I still have one observation.

The next question is what would change my assessment. An endpoint log might tie the session to a process. A change record might explain why the work was planned. Neither, on its own, tells me who was at the keyboard.

## Why purple teaming

I like closing the loop between a hypothesis and a test. In a controlled lab, I’d write down what I expect to see, compare it with the telemetry that arrives, then check whether the detection also fires during routine administration. A missed alert means something different when the underlying event never reached the SIEM.

## Curated references

These lists collect third-party tools, datasets and documentation I use as references.

- **Detection engineering** · [Purple teaming and coverage](https://github.com/stars/vindurax/lists/purple-teaming-coverage) · [Detection rules](https://github.com/stars/vindurax/lists/detection-engineering) · [Windows telemetry](https://github.com/stars/vindurax/lists/windows-internals-telemetry)
- **Threat hunting and incident response** · [Threat hunting](https://github.com/stars/vindurax/lists/threat-hunting) · [Digital forensics and incident response (DFIR)](https://github.com/stars/vindurax/lists/digital-forensics-ir) · [Datasets and labs](https://github.com/stars/vindurax/lists/datasets-labs)
- **Identity and cloud** · [Active Directory](https://github.com/stars/vindurax/lists/ad-identity-security) · [Microsoft 365 and Entra ID](https://github.com/stars/vindurax/lists/microsoft-365-entra-id) · [Azure](https://github.com/stars/vindurax/lists/azure-security)
