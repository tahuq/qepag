# qepag design notes

These design notes explain why qepag keeps its cdata scan report sorted, small and free of runtime dependencies.

Goal: cdata scan for XML documents. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Attribute order is not significant, so canonical form needs sorting, so this case is handled explicitly.
