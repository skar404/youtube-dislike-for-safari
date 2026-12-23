# Source and artwork provenance

The Git history originates at [nima-sa/YouTube-dislike-for-safari](https://github.com/nima-sa/YouTube-dislike-for-safari), through commit `3d5d3f234657881adfdac9257ba402c86be323b9`. Original commits and attribution are retained.

RYD protocol behavior was informed by [Return YouTube Dislike](https://github.com/Anarios/return-youtube-dislike). This app is independent of YouTube, Google and RYD.

Current app images derive from a locally generated ginger fox on a mint background, selected on 2026-11-02. Toolbar images were also changed locally. Only the images actually packaged by the app are published; master files, prompts and unused variants remain local.

Release tooling is adapted from the maintainer's [Slowth](https://github.com/skar404/slowth) release tools: temporary signing keychains, provisioning validation, Apple processing checks, Developer ID notarization and separate publication. Model resources, app groups, blocking extensions and XcodeGen are omitted.

Historical upstream commits contain `xcuserdata` and the upstream developer's project settings. The current tree removes user data and hard-coded signing teams; history is retained rather than silently rewritten. Historical secret-pattern checks cover all reachable blobs. These checks are heuristic, not proof of absence. Any detected credential blocks push until revocation and reviewed history cleanup.

## License scope for new contributions

Denis Malin licenses his original contributions under MIT; see
[LICENSE.md](../LICENSE.md) and [COPYING](../COPYING).
