# Service Lead Agent Template

An open-source template for an AI lead-capture agent for local service
businesses — plumbing, HVAC, electrical and other trades.

Most trade businesses lose jobs because enquiries come in after hours, are
incomplete, or take too long to answer. This template provides a guided
chat assistant that collects a complete, structured enquiry (problem,
urgency, location, contact details, callback preference) and hands it to
the business as a clean summary — ready to act on.

## Features

- Guided enquiry flow that asks only for missing information
- Urgency detection (e.g. no heating, water damage, gas smell safety case)
- Structured lead summary for the business (email-ready format)
- Configurable per business: services, service area, opening hours, tone
- German and English flows
- No customer data leaves your infrastructure unless you configure it

## Status

Early stage. The reference implementation is being cleaned up and moved
into this repository. Issues and contributions are welcome — see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Configuration

Copy `examples/business.config.example.json` and adapt it to your business:
name, trades, services, service area (postal codes), opening hours and
notification target.

## License

MIT — see [LICENSE](LICENSE).
