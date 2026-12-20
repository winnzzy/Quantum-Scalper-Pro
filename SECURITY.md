# Security Policy

Quantum Scalper Pro can connect to trading venues, so security reports are
treated seriously.

## Supported versions

The project is in early development. Security fixes are applied to the latest
code on the `main` branch. There are no separately supported release branches
yet.

## Reporting a vulnerability

Please do not open a public issue for a suspected vulnerability, exposed
credential, authentication bypass, unsafe order path or risk-control bypass.

Use GitHub's private vulnerability reporting for this repository if it is
available. If that option is not shown, contact the maintainer through the
GitHub profile at <https://github.com/winnzzy> and ask for a private channel
without including exploit details or credentials in the first message.

A useful report includes:

- the affected component and version or commit;
- the impact and the conditions required to trigger it;
- clear reproduction steps using test, demo or paper accounts only;
- sanitized logs or screenshots with secrets and account identifiers removed;
- any suggested fix, if you have one.

Please allow reasonable time for investigation and a fix before public
disclosure.

## Safe use

- Keep live trading disabled until historical validation and paper trading are
  complete.
- Use testnet or demo credentials during development.
- Give exchange and broker credentials the minimum permissions required.
- Never enable withdrawal permissions for trading credentials.
- Store secrets only in your local environment or a dedicated secret manager.
- Rotate any credential immediately if it may have been exposed.
