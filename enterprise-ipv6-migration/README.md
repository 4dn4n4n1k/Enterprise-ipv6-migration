# Enterprise IPv6 Migration

A structured workspace for planning, simulating, documenting, and validating an enterprise IPv4-to-IPv6 migration.

## Folder guide
- `docs/`: requirements, architecture, addressing, routing, migration, risks, and test reports.
- `topology/diagrams/`: logical and physical topology diagrams.
- `topology/packet-tracer/`: Cisco Packet Tracer project files (`.pkt`).
- `configurations/`: device configurations grouped by site.
- `evidence/screenshots/`: screenshots of topology and verification.
- `evidence/packet-captures/`: `.pcap`/`.pcapng` captures.
- `evidence/test-results/`: command output and test logs.

## Suggested workflow
1. Complete `docs/01-requirements.md`.
2. Design and document the topology and addressing plans.
3. Build and validate the lab in Packet Tracer.
4. Save configurations and evidence as you test.
5. Complete the migration plan, risk register, and testing report.

## Safety
Use documentation and lab simulation first. Do not apply configurations to a production network without authorization, review, a maintenance window, and a tested rollback plan.
