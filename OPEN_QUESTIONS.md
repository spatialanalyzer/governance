# Open Governance Questions

This register makes incomplete policy visible. An unresolved item is not
permission to act without judgment; maintainers should use the existing
consensus process and avoid irreversible commitments when practical.

## Accepted Briosa implementation constraints

The following technical mechanics are accepted Briosa architecture. They
constrain implementations but do not settle the release and support policies
listed later in this register.

- Public MP contracts use the protobuf package `briosa` for every exact
  SpatialAnalyzer target, with release-neutral service, message, and field
  names. Exact SpatialAnalyzer releases instead identify products, artifacts,
  packages, and runtime compatibility gates. Each target is a complete,
  isolated product validated independently against its exact release, and one
  running server is locked to one release; matching public names do not imply
  wire or behavioral compatibility or permit nearest-version fallback. See
  [Briosa operation and protocol model](https://github.com/spatialanalyzer/briosa/blob/main/docs/architecture/operation-and-protocol-model.md)
  and
  [exact-target product model](https://github.com/spatialanalyzer/briosa/blob/main/docs/architecture/exact-target-product-model.md).
- The exact SpatialAnalyzer release configured by the built target, the
  activated SDK engine/type library version, and the connected SpatialAnalyzer
  application version are distinct claims. Runtime evidence takes precedence,
  missing or mismatched identity fails closed, and `ConnectEx` alone is not
  readiness:
  - The activated-SDK claim must be an exact match before any probe is issued.
    One bounded, read-only readiness probe per attachment (the MP step
    `Make a System String` with `String Content` = `SA Version` and no format
    string) then reads the connected application's version; MP work (including
    interaction-mode commands) is admitted only when that claim also matches.
  - Reading the connected application's version this way is **Provisional**
    until the vendor confirms the string's format and meaning
    ([briosa#70](https://github.com/spatialanalyzer/briosa/issues/70)). On one
    licensed installation of each release, with matching SDK and application,
    the step returned that release in the same format. In a licensed
    mixed-release check, the activated SDK was `2026.1.0529.7` and the probe
    recognized `2024.1.0508.5`, the release of the application started first.
    The start order and returned release support the inference that the SDK
    attached to the 2024 application. The attachment had no independent
    confirmation.
  - An operator may attest either claim independently with an explicit version
    and a non-sensitive evidence reference. A matching SDK attestation permits
    the probe when the activated SDK's runtime version is unavailable. A
    matching connected-SA attestation permits MP admission only when the probe
    succeeds with MP code `2` and retrieves unrecognized text. For each claim,
    runtime evidence takes precedence over attestation.
  - Both exact targets, SpatialAnalyzer `2026.1.0529.7` and `2024.1.0508.5`,
    implement the rule documented in
    [Briosa runtime boundary and lifecycle](https://github.com/spatialanalyzer/briosa/blob/main/docs/architecture/runtime-boundary-and-lifecycle.md).
    [briosa#476](https://github.com/spatialanalyzer/briosa/issues/476)
    tracks the licensed validation work for both targets.
- Briosa semantic version, exact SpatialAnalyzer target, Windows runtime
  architecture, behavioral compatibility major and revision, protocol artifact
  snapshot, and language-client package version are independent coordinates.
  First-party clients are published per exact target and lock one reviewed
  protocol artifact for reproducible generation; contract-aware clients then
  validate the selected server's exact target and behavioral compatibility, so
  a compatible server need not match that artifact's release. Shared semantics
  stay in Briosa; clients do not redefine them. See
  [Briosa exact-target product model](https://github.com/spatialanalyzer/briosa/blob/main/docs/architecture/exact-target-product-model.md)
  and
  [client behavioral contract](https://github.com/spatialanalyzer/briosa/blob/main/docs/architecture/client-library-behavioral-contract.md).
- The server release gate runs published contract-aware first-party clients
  only for the server's current behavioral compatibility major. When a server
  release changes the compatibility major, the gate also keeps the previous
  major's published clients as negative checks that must reject the
  incompatible server before launch; those previous-major clients may be
  retired from the gate once the new major has shipped. Clients for older
  majors are retired from the live gate, though their historical compatibility
  evidence remains recorded and verifiable. Relying on a client for an older
  compatibility major therefore requires keeping a compatible older server
  installation; this window defines only what the automated fake-SDK release
  gate tests and does not establish a product support window, bug-fix
  commitment, release cadence, or long-term-support policy. See
  [Briosa installation selection and behavioral compatibility](https://github.com/spatialanalyzer/briosa/blob/main/docs/architecture/installation-selection-and-compatibility.md#evidence-and-migration),
  [compatibility evidence](https://github.com/spatialanalyzer/briosa/blob/main/compatibility/README.md),
  and [briosa#250](https://github.com/spatialanalyzer/briosa/issues/250).

## Institutional and legal

- What is the final form of the relationship among the independent project,
  Hexagon, and the founders' employers?
- What exact Hexagon legal entity owns the SpatialAnalyzer and New River
  Kinematics marks, and what attribution language has Hexagon approved?
- What public terminology may be used for Hexagon's endorsement or
  sponsorship?
- Who owns the Briosa name, and should a trademark application be filed?
- What written permissions govern Hexagon logos and product branding?
- Will the project use a DCO, a CLA, another provenance process, or ordinary
  Apache-2.0 inbound licensing?
- Is written confirmation needed for redistribution of each category of
  generated COM interface artifact?

## Leadership and decisions

- What permanent process resolves a deadlock?
- How are non-founding maintainers nominated and approved?
- When does a maintainer become inactive or emeritus?
- What process governs resignation, removal, or emergency suspension?
- How is permanent Lead Architect succession handled after an interim
  appointment?
- What governance model should replace the founding model as the community
  grows?

## Community

- Which formal code of conduct and enforcement process, if any, should be
  adopted?
- How will confidential conduct reports be received and adjudicated?
- Under what conditions may a community-created language client become an
  official organization project?
- What response-time expectations, if any, should maintainers publish?
- Which channels are official for support and community discussion?

## Releases and compatibility

- What release-governance relationship should apply among Briosa semantic
  versions, behavioral compatibility majors and revisions, protocol artifacts,
  and independently versioned language clients?
- Which SpatialAnalyzer releases will initially be supported?
- How long will each Briosa/SpatialAnalyzer pairing receive fixes?
- Which server and language-client releases should be coordinated, despite
  retaining independent version identities?
- What release cadence, product support window beyond the server release
  gate's retained-client window, and long-term-support policy will apply?
- What deprecation and migration policy should apply when support for an exact
  SpatialAnalyzer target ends?
- What automated conformance testing is required before claiming
  compatibility?

## Security and operations

- What acknowledgment and remediation targets should apply to vulnerability
  reports?
- Which maintainers should have organization-wide security-manager access?
- What is the official private fallback contact if GitHub private
  vulnerability reporting is unavailable?
- What incident-response and credential-rotation procedures are required?

## Funding and assets

- Will Boeing, Hexagon, a fiscal host, or another sponsor fund recurring
  services?
- Should the project form or join a legal entity?
- How should cash sponsorships, reimbursements, taxes, and financial
  reporting be handled?
- What spending threshold should require joint approval?
- Which critical services require a second administrator, and by what date?

## Review

The Founding Maintainers should review this register periodically and convert
settled answers into the relevant policy document. No fixed review interval
has yet been adopted.
