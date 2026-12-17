# nadik design notes

These design notes explain why nadik keeps its precision stats report sorted, small and free of runtime dependencies.

Covers precision stats for measured quantities. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Floating-point rounding makes repeated unit conversion drift, so this case is handled explicitly.
