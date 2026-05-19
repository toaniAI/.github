<div align="center">

<img src="./banner.png" alt="toani" width="100%" />

# toani

### Your Agent knows how to think. toani makes it safe to act.

toani lets your Agent do what only you used to dare — securely, within policy, fully auditable.

[Website](https://www.toani.ai/) · [X](https://x.com/toani_ai)

</div>

---

## What we're building

AI agents can reason, plan, and execute — but the moment they need a real
credential to log into a dashboard, hit an API, or move money, that secret
leaks into the agent's process, logs, and LLM context.

toani is the trust layer between humans and autonomous agents: it lets an agent
*act* on your behalf without ever holding your secrets, while keeping every
action policy-bound and fully auditable.

## Projects

**[toani Vault](https://www.toani.ai/)** — Zero-trust credential vault for AI Agents. Plaintext credentials never leave the TEE hardware security environment.

## Get started

Install the Vault CLI:

```bash
npm install -g @toani/vault-cli@latest
export TOANI_BASE_URL="https://api.toani.ai"

toani login     # browser-guided: sign in → create a credential → issue a token
toani doctor    # verify your setup
```

Full guide → [docs.toani.ai/about-toani/quickstart](https://docs.toani.ai/about-toani/quickstart)
