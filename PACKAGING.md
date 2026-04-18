# Packaging Notes

This open-source packaging pass is a V1 extraction for `OpenClaw Event Spine`.

Goals of this extraction:

- keep the public name stable
- preserve the orchestrator-owned architecture boundary
- remove workstation-specific paths and local relay-specific deployment assumptions
- publish a clean V1 boundary and acceptance baseline

Non-goals of this packaging pass:

- turning the current local implementation into a polished pip package
- shipping a full installer/runtime manager
- expanding functionality beyond the accepted V1 boundary
