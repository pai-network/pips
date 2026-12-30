# PAI Improvement Proposals

PAI is an open protocol for one memory that belongs to its user, and that every AI app and AI device can share.

The [PAI specification](https://github.com/pai-network/pai-protocol/blob/main/spec/pai-spec-0.1.md) changes through PAI Improvement Proposals (PIPs). Anyone can write one. Every proposal, comment and decision is public.

## Proposals

A proposal is in one of five stages: Draft, Discussion, Review, Decided (accepted or declined) and Enacted. It can also be withdrawn. Until it is decided, a proposal is an open pull request.

| PIP | Title | Stage | Privacy-critical | |
|---|---|---|---|---|
| 0001 | [How the PAI specification changes](https://github.com/pai-network/pips/blob/pip-0001/pip-0001.md) | Discussion | No | [Discuss](https://github.com/pai-network/pips/pull/1) |
| 0002 | [The default relay's address](https://github.com/pai-network/pips/blob/pip-0002/pip-0002.md) | Discussion | Yes | [Discuss](https://github.com/pai-network/pips/pull/2) |
| 0003 | [Correcting a memory another source wrote](https://github.com/pai-network/pips/blob/pip-0003/pip-0003.md) | Discussion | Yes | [Discuss](https://github.com/pai-network/pips/pull/3) |
| 0004 | [`derived_from` and sensitivity on import](https://github.com/pai-network/pips/blob/pip-0004/pip-0004.md) | Discussion | Yes | [Discuss](https://github.com/pai-network/pips/pull/4) |
| 0005 | [Signatures on small devices](https://github.com/pai-network/pips/blob/pip-0005/pip-0005.md) | Discussion | Yes | [Discuss](https://github.com/pai-network/pips/pull/5) |
| 0006 | [Maker ids](https://github.com/pai-network/pips/blob/pip-0006/pip-0006.md) | Discussion | No | [Discuss](https://github.com/pai-network/pips/pull/6) |
| 0007 | [Device Passport](https://github.com/pai-network/pips/blob/pip-0007/pip-0007.md) | Discussion | Yes | [Discuss](https://github.com/pai-network/pips/pull/7) |
| 0008 | [Fifteen small gaps](https://github.com/pai-network/pips/blob/pip-0008/pip-0008.md) | Discussion | Some items | [Discuss](https://github.com/pai-network/pips/pull/8) |

All eight are open for discussion until at least 14 days after 2026-12-30. None of them has been decided. We already follow PIP-0001 while it is being discussed.

## Propose a change

1. Look through the list above, and through the specification's [open questions](https://github.com/pai-network/pai-protocol/blob/main/OPEN-QUESTIONS.md). Your question may be there already.
2. Copy [`pip-template.md`](pip-template.md) to `pip-xxxx.md` and fill in every section.
3. Open a pull request with it. A steward gives it a number, and you rename the file.
4. Answer comments and revise. This takes at least 14 days.
5. The stewards review it and decide. The decision is written into the proposal, with its reasons.

[PIP-0001](https://github.com/pai-network/pips/blob/pip-0001/pip-0001.md) has the full rules.

**Please do not open a proposal for:**
- **a vulnerability.** Report it privately, as [SECURITY.md](https://github.com/pai-network/pai-protocol/blob/main/SECURITY.md) says.
- **a typo or a broken link.** Open a pull request in [pai-protocol](https://github.com/pai-network/pai-protocol).
- **a bug in the reference node, relay or an SDK.** That belongs to [pai-node](https://github.com/pai-network/pai-node).
- **a maker id.** Makers can ask for one from 2027.05.

## Stewards

| Role | Who |
|---|---|
| Specification stewards: maintain the specification and decide on proposals | Darcy Jia |
| Security review of privacy-critical proposals | To be named. Until then, no privacy-critical proposal is decided. |

Until the PAI Foundation has named its stewards, PAI, the company that started the protocol, runs this process in its place and names them.

## License

[Apache-2.0](LICENSE), like the specification. A proposal is contributed under the same license.
