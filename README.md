# Participant canary

An internal test of [Agentic-Datacenter](https://github.com/agentic-datacenter/agentic-datacenter)'s participant journey, end to end.

`.github/workflows/agentic-datacenter.yml` is `examples/ci/agentic-datacenter.yml`, copied word for word, with nothing set: it runs the MIT starter gate the example ships with. If what a new participant gets by copying the example breaks anywhere (the run, the weekly report, the attestation, the monthly result that Agentic-Datacenter reads by itself), it breaks here first.

This is **not a participant**. It is never enrolled, listed, ranked or sealed, and its figures are the starter's, not a governance system's.
