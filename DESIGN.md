# bamim design notes

These design notes explain why bamim keeps its subject score report sorted, small and free of runtime dependencies.

Covers subject score for email addresses and headers. Out of scope: everything else.

- Reproducible output, ordered findings.
- Offline, no packages beyond the standard library.
- Plus addressing (user+tag) is supported by many providers but not all, so this case is handled explicitly.
