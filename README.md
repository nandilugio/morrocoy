# morrocoy

Tools for letting AI agents work with broad autonomy without handing them your machine or your credentials. Two components, each usable on its own:

- **[cayo](cayo)**: isolated workspaces. Each one a container in a VM of its own, seeing only what you give it and reaching the network only through an allow-list. Built and in use.
- **[penyero](penyero)**: a broker for privileged operations. The agent requests, you approve, penyero runs it with credentials the agent never sees, you review the output, and the result goes back. It needs an isolating deployment such as cayo. Specification stage: no code yet.

Morrocoy is a national park on Venezuela's coast, a scatter of cays (*cayos*) that small fishing boats (*peñeros*) take people between.

Licensed under the [MIT License](LICENSE).
