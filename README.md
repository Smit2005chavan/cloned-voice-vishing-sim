# AI Vishing Awareness Simulation

A consent-based cybersecurity awareness research project exploring how AI-generated voice impersonation can affect human trust and verification behaviour. The project documents a controlled internal simulation and its defensive learning outcomes.

> **Purpose:** security awareness, resilience measurement, and education. This repository is not a ready-to-run calling or impersonation toolkit. Operational components that could enable misuse are intentionally excluded.

## Project overview

Voice-based social engineering is becoming more convincing as speech synthesis and conversational AI improve. This project examined the problem in a controlled, authorised setting to help understand whether participants follow safe verification practices when faced with a simulated, high-pressure request.

The work was designed around a simple defensive principle: **independent verification must always be encouraged and rewarded.**

## Reported evaluation

The project README's original evaluation reports:

- **27** controlled test calls.
- **92.6%** of participants correctly refused to disclose the simulated verification code.

These figures describe this limited internal exercise only. They are not a generalisable estimate of employee resilience or a prediction of real-world outcomes. The sample size, participant group, and test conditions should be considered when interpreting the result.

## System overview

The documented prototype combined the following services and components:

| Component | Role in the documented prototype |
|---|---|
| Twilio | Telephony service used in the controlled exercise |
| FastAPI | Backend orchestration layer |
| Deepgram Nova-2 | Speech-to-text service |
| Groq | Conversational language-model service |
| F5-TTS | Speech-synthesis component |
| PyTorch and librosa | Supporting audio and model tooling |
| ngrok | Development connectivity during testing |

The engineering notes describe the system boundaries, design trade-offs, and latency considerations at a high level. See [Architecture notes](./docs/ARCHITECTURE.md).

## Defensive learning objectives

- Understand how synthetic voice and conversational AI can increase the credibility of social-engineering attempts.
- Encourage verification through a trusted, independent communication channel.
- Reinforce that employees should never disclose passwords, authentication codes, or sensitive information during unsolicited calls.
- Evaluate awareness exercises using transparent, consent-based and privacy-conscious procedures.
- Convert observations into practical training and incident-reporting improvements.

## Ethical use and safeguards

This project was documented as an authorised internal awareness exercise. Any comparable exercise must have explicit organisational approval, informed governance, and appropriate participant safeguards.

- Use only approved participants and test contact details.
- Clearly define scope, retention, access, and deletion rules before collecting any data.
- Do not impersonate real people without explicit authorisation.
- Never request real passwords, MFA codes, financial information, or access credentials.
- Stop the exercise when a participant expresses concern or requests verification.
- Make independent verification an encouraged success outcome, never an obstacle to overcome.
- Do not use this project to contact, deceive, harass, or target members of the public.

## Repository contents

- [Architecture notes](./docs/ARCHITECTURE.md) — high-level system design and engineering considerations.
- [Example configuration](./config.example.py) — non-secret configuration reference.
- [Requirements](./requirements.txt) — dependency list for the documented project environment.
- [License](./LICENSE) — MIT License.

The live call-triggering workflow, detailed impersonation prompts, and operational voice-cloning pipeline are intentionally not included. This repository is a project case study and defensive-awareness reference, not a deployable vishing system.

## Technology

**Python** · **FastAPI** · **Twilio** · **Deepgram** · **Groq** · **F5-TTS** · **PyTorch** · **librosa**

## Responsible disclosure and contact

For questions about the project or responsible security research, please use [GitHub Issues](https://github.com/Smit2005chavan/cloned-voice-vishing-sim/issues). Do not post personal data, phone numbers, credentials, or sensitive recordings.

---

Developed by [Smit Chavan](https://github.com/Smit2005chavan) as a cybersecurity awareness project.
