# ydp-core

`ydp-core` is the bounded, async-only communication runtime used by `ydp` and
custom CDP-compatible protocol bindings.

It provides request correlation, flattened session routing, bounded event
subscriptions, cancellation-aware local lifetimes, and WebSocket/TLS transport.
It does not launch browsers or implement browser automation concepts such as
pages, frames, locators, retries, reconnection, or replay.

This is a pre-1.0 release. Public APIs may change before 1.0.0.

Licensed under the [MITNC-1.1](LICENSE).
