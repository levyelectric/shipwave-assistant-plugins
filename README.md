# ShipWave for Claude Code and Codex

Mail a finished US letter or prepare a domestic parcel label from chat. Give your assistant the final document or package measurements and both addresses. Review the proof or shipping rate on ShipWave, pay, and return to the conversation for available tracking.

[Watch the demo and get setup instructions](https://shipwave.app/docs/ai-label-checkout) · [Privacy](https://shipwave.app/privacy) · [Support](https://shipwave.app/docs/ai-label-checkout#support)

## Claude Code

```sh
claude plugin marketplace add levyelectric/shipwave-assistant-plugins
claude plugin install shipwave@shipwave
```

## Codex

Download and unzip the [first-party installer](https://shipwave.app/api/integrations/assistant-plugins), then run these commands from the enclosing directory.

```sh
codex plugin marketplace add ./shipwave-assistants
codex plugin add shipwave-shipping@shipwave
```

Sign in to your ShipWave account and approve the requested permissions. A letter or label checkout still requires your review and payment on ShipWave.
