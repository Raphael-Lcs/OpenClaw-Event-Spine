# Architecture Notes

This source tree is kept intentionally light for the first public package cut.

The private/local implementation from which this was extracted contained environment-specific paths,
relay-specific wiring, and workspace-specific state locations. Those details were not copied directly
into the public package layout.

The public V1 package preserves:

- ownership model
- event flow model
- lifecycle model
- replay/audit boundaries
- acceptance evidence
