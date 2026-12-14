<!-- markdownlint-disable no-emphasis-as-heading -->
# Release Notes of the twinsphere Cloud Platform

The twinsphere Cloud Platform follows the semantic versioning format in the form major.minor.patch:
[https://semver.org/](https://semver.org/).

---

## Cloud 1.35

*Released on DD-MMM-yyyy*.

**What's new:**

- **[API]** **AI agents** - your tenant offers a read-only [MCP server](cloud-mcp.md) at
    `https://{twinsphereTenantURL}/mcp`. AI agents such as Claude, GitHub Copilot or Cursor find twins by ID, name,
    serial number, part number or order code and give an overview of a twin, limited to the data you can read. The
    tenant overview in the [Manage UI](management-ui.md) shows the MCP URL and the client ID.

---

## Cloud 1.34

*Released on 10-Dec-2026*.

**Breaking changes:**

- **[Deprecation]** **[API]** **Clear separation of the Twin API and the Sphere API** - see the entry of the same
    name under **What's new**. The IDTA AAS API of each tenant moved under `/twin`, and the AASX import and the search
    moved into the Sphere API (see [API Base and Documents](cloud-documentation.md#api-base-and-documents)). The
    previous paths and URLs below still work, but **they are deprecated**, so please update your clients as soon as
    possible. We will announce in advance when the previous paths are removed.

    | Previous                                                     | New                           |
    |--------------------------------------------------------------|-------------------------------|
    | Twin API without `/twin`, for example `/api/v3/shells`       | `/twin/api/v3/shells`         |
    | `/api/v3/files` (also `v3.0`, `v3.1`; deprecated since 1.21) | `/sphere/api/v1/files`        |
    | `/api/v3/sphere/import` (also `v3.0`, `v3.1`)                | `/sphere/api/v1/import`       |
    | `/api/v3/sphere/search` (also `v3.0`, `v3.1`)                | `/sphere/api/v1/search`       |
    | `/swagger/v3/swagger.json`                                   | `/twin/api/v3/openapi.json`   |
    | `/sphere/swagger/v1/swagger.json`                            | `/sphere/api/v1/openapi.json` |
    | `/swagger/index.html` (redirects)                            | `/twin/swagger/index.html`    |

**What's new:**

- **[API]** **Clear separation of the Twin API and the Sphere API** - we completed the separation of the official
    IDTA AAS API, which we call the Twin API, from our proprietary extensions around the standard, which we call the
    Sphere API. Each API is served under its own base, with its own OpenAPI document and its own Swagger UI. See
    [API Base and Documents](cloud-documentation.md#api-base-and-documents)

    | API        | Base URL                                              |
    |------------|-------------------------------------------------------|
    | Twin API   | `https://{twinsphereTenantURL}/`**`twin`**`/api/v3`   |
    | Sphere API | `https://{twinsphereTenantURL}/`**`sphere`**`/api/v1` |

- **[API]** **Documents for client generators** - both APIs offer a second OpenAPI document that OpenAPI Generator
    (C#, Java, Go) and oapi-codegen turn into a working client. See [Client Generation](cloud-client-generation.md)

- **[API]** **IDTA service profiles** - the Twin API implements the service profiles (SSP) below of the IDTA
    specification Part 2 (v3.1.3) and serves every operation of the profiles it declares. `GET /twin/api/v3/description`
    lists the profiles of the repository base, and `GET /twin/{instance}/api/v3/description` those of a registry or
    discovery instance. See [IDTA Profiles](cloud-documentation.md#idta-profiles)

    | Service                        | Profiles                                   |
    |--------------------------------|--------------------------------------------|
    | AAS Repository                 | Full, Read, Query                          |
    | Submodel Repository            | Full, Read, Template, Template Read, Query |
    | Concept Description Repository | Full                                       |
    | AAS Registry                   | Full, Read, Bulk, Minimal Read             |
    | Submodel Registry              | Full, Read, Bulk                           |
    | Discovery                      | Full, Read                                 |

    The registries and the discovery of the repository base, which are implicit, declare only their read profiles

**Important changes:**

- **[API]** The serialization modifiers take effect as IDTA defines them: `level=core` returns only the direct
    children of the requested submodel or element, without their own children, and `extent=withBlobValue` is
    case-insensitive. An unknown `level` or `extent` answers `400` instead of being ignored. See
    [Serialization Modifiers](cloud-documentation.md#serialization-modifiers)
- **[API]** `GET /serialization` includes the concept descriptions by default (`includeConceptDescriptions=true`),
    and answers `Accept: application/aas+zip` and `application/asset-administration-shell-package+xml` with an AASX
    package instead of XML
- **[API]** Stricter input validation, answered with `400`: an empty filter (`semanticId`, `assetType`, `assetIds`)
    instead of returning everything, an `assetType` that is not base64url-encoded, an overlong `semanticId` or
    `assetType`, a JSON body with a duplicate property, the `$value` or `$metadata` of a Capability or Operation, and
    the bulk status or result of an unknown instance
- **[API]** `GET …/submodel-elements/$value` answers each element as an object keyed by its idShort, for example
    `{"result":[{"Temperature":"21.5"},…]}`, instead of a list of values without idShorts. Elements without a value
    are left out. IDTA describes the page as a single object; the array is a documented deviation, see
    [Serialization Modifiers](cloud-documentation.md#serialization-modifiers)
- **[API]** `$path` now answers as IDTA specifies: the path of an element starts with the element itself, for example
    `["Docs","Docs.Title"]` instead of `["Title"]`. `$path` of an element that cannot have children answers `400`
- **[API]** `$reference` now answers as IDTA specifies: the first key of an element reference holds the submodel's id
    instead of its idShort, and `GET /shells/$reference` answers model references (`ModelReference`) instead of
    external references
- **[API]** `$metadata` now answers as IDTA specifies: the metadata of an element leaves out `entityType`, `first`,
    `second`, `annotations` and `contentType`
- **[API]** The bulk operations of the registries now answer as IDTA specifies: `GET …/bulk/status/{handleId}`
    answers a finished operation with `302` to `…/bulk/result/{handleId}` instead of `200` with the outcome. The
    result answers `204` on success and `400` with the messages on failure. An accepted bulk request carries the status
    URL in its `Location` header
- **[API]** `DELETE /shells/{aasIdentifier}/submodel-refs/{submodelIdentifier}` answers `404` with the error code
    `submodel-reference-not-found` when the shell does not reference the submodel, as IDTA specifies. It answered
    `204` when the shell referenced no submodel at all, and `500` when it referenced other submodels

**Fixes:**

- **[API]** An element posted into a collection or list without a value is kept
- **[API]** The `Location` of a created concept description and submodel reference points to the created resource
- **[API]** `$reference` of a relationship element answers instead of failing with `500`
- **[API]** An idShortPath whose element has a child of the same idShort, for example `Docs.Docs`, resolves to the
    child
- **[API]** A request body without a supported content type answers `415` instead of `500`
- **[API]** **[SphereAPI]** A form upload, for example an import, with a field named with an open bracket no longer
    fails with `500`

---

## Cloud 1.33

*Released on 01-Dec-2026*.

**Breaking changes:**

- **[Filter]** Removed the Shell Filter Queries endpoint (`POST /filter/shells`), deprecated since Cloud 1.28 —
    please use the AAS [Query Language](cloud-documentation.md#query-language) (`POST /query/shells`) instead. File
    Filter Queries (`POST /filter/files`) are not affected

**What's new:**

- **[ManageUI]** **BNAC Connector UI** - the tenant's **BNAC** page shows an overview of the requests and lists
    them. Open a request to sync it, pin or release shells, deliver line items and finalize it. See
    [Follow the requests in the Manage UI](cloud-bnac-fulfillment.md#follow-the-requests-in-the-manage-ui).
- **[ManageUI]** **Access policies** - create, edit and delete the [ABAC](cloud-abac.md) policies of a tenant, and
    check what a user, group or service account may access and which policies grant it
- **[BNAC]** **Insights** - new endpoints count the fulfillments per state, partner, issue or code, and the
    requests received, finalized and closed in a period. The fulfillment list can be filtered by issue and by the
    time of discovery. See [Count fulfillments](cloud-bnac-fulfillment.md#count-fulfillments) and
    [Fulfillment activity](cloud-bnac-fulfillment.md#fulfillment-activity).
- **[BNAC]** **Errors with codes** - a fulfillment and each of its line items have a list of `errors`, each with a
    `code` and a `message`. The code tells a failed sync, delivery or finalization apart. See
    [Errors](cloud-bnac-fulfillment.md#errors).
- **[API]** **Submodel Registry** with the IDTA profiles SSP-001 and SSP-003 (bulk operations),
    available under the instance name of your shell registry, see
    [Standard Submodel Registry](cloud-documentation.md#standard-explicit-submodel-registry)
- **[Security]** Your tenant's APIs and twinsphere Viewer can be **restricted** to the **IP ranges** you provide, see
    [IP Allowlist](cloud-ip-allowlist.md)
- **[SphereAPI]** **Exact and live statistics** - the counts of shells, submodels, concept descriptions, files,
    asset links and descriptors are exact and follow every change within seconds, where they were hourly estimates
    before. See [Statistics](cloud-statistics.md).

**Important changes:**

- **[Security]** `tenant-semantic-connector-writer` can now read all AAS data of the tenant, and
    `tenant-bnac-fulfillment-operator` can read and query it. See [Roles](management-roles.md)
- **[API]** The implicit shell and submodel registries announce the latest API version in their descriptors:
    `AAS-3.1` and `SUBMODEL-3.1`, with an `href` under `/api/v3.1/`
- **[ManageUI]** A session ends 4 hours after sign-in.
- **[BNAC]** A fulfillment has the `priority` your customer gave the request in SAP BNAC: `low`, `medium` or `high`
- **[BNAC]** The package delivered to SAP BNAC no longer contains the shell's `specificAssetIds`. SAP BNAC refused
    a shell with more than one. See [Data requirements](cloud-bnac-fulfillment.md#data-requirements).
- **[API]** **Error codes**: the `code` of an error message now identifies the error case, for example `aas-not-found`
    or `validation-failed`, instead of repeating the HTTP status (for example `"404"`). All codes are listed in
    [Error Codes](error-codes.md).
- **[Security]** Security attributes on files keep their case, so an access policy matches a file exactly like the
    Shell or Submodel it inherited its attributes from. File Filter Queries (`POST /filter/files`) therefore match
    security attributes in their exact case, except for the `twinsphere.io/security-attribute/` prefix. All other file
    attributes stay case-insensitive
- **[Deprecation]** **[BNAC]** The `lastError` of a fulfillment and of its line items is deprecated — please use
    `errors` instead. `lastError` is still returned and holds the message of the last entry of `errors`
- **[API]** The [shell](cloud-documentation.md#standard-explicit-shell-registry) and
    [submodel](cloud-documentation.md#standard-explicit-submodel-registry) registries name the descriptor lists as
    IDTA does: `extensions`, `specificAssetIds` and `submodelDescriptors`. A request with the old names
    `extension`, `specificAssetId` or `submodelDescriptor` is answered with `400`. Stored descriptors are migrated,
    and empty lists are left out
- **[API]** Descriptors are validated as IDTA specifies them, for example an endpoint requires `interface` and `href`
- **[SphereAPI]** The [statistics](cloud-statistics.md) response no longer contains `lastCollectedAt`
- **[API]** Times in query parameters accept only ISO 8601, for example `2026-11-30` or `2026-11-30T08:00:00Z`. A
    time without a time zone is read as UTC, and the `+` of an offset has to be sent as `%2B`. Other formats are
    answered with `400`. This applies to the statistics, the SAP BNAC Fulfillment Service and the activity of the
    Manage API

**Fixes:**

- **[BNAC]** The error of a failed sync is now also removed by the next successful sync when the request has
    ended, waits for your customer or has no configured partner
- **[BNAC]** A failed sync no longer replaces the error of a failed finalization
- **[BNAC]** A line item that is delivered again keeps the error when that delivery fails. Before, the next sync
    removed it
- **[BNAC]** A shell that was matched automatically and deleted before its delivery is released, so that another
    shell can be matched
- **[API]** `Location` headers use `https` instead of `http`
- **[API]** An import that is refused for its upload answers `400` instead of `500`
- **[Events]** No change is lost anymore when the event processing restarts or fails, or when old events are
    cleaned up. This affects the MQTT change events and the AAS Query Language
- **[Events]** Deleting a shell or submodel that is already deleted no longer sends a second deleted event
- **[ManageUI]** Signing out of twinsphere ID no longer asks which account to sign out of

---

## Cloud 1.32

*Released on 29-Oct-2026*.

**Breaking changes:**

*Note: The SAP BNAC Fulfillment Service is still experimental. Even though we try to avoid or minimize breaking
changes, some of these are necessary for a future stable version.*

- **[BNAC]** (experimental) **Partner ID instead of partner name**: to support filtering, automatic matching and future
    UI features around BNAC, we are changing the main partner identification key to an ID instead of the loose,
    string-based parameter `name`. The partner ID should be a short, readable, lowercase string. This results in a few
    breaking changes at this point:

    - **Configuration**: a few fields of the configuration are renamed, and they are migrated automatically. However,
        the configured partners are removed, because you need to choose a new ID for each of them.
    - **GET /bnac/fulfillments**: the `partnerId` parameter switches to the new partner ID, and the new
        `bnacBusinessPartnerId` parameter filters by the partner IDs on the BNAC side.

        - `GET /bnac/fulfillments?partnerId=oi4` filters by the fulfillment partner ID
        - `GET /bnac/fulfillments?bnacBusinessPartnerId=9CD321554...` filters by the business partner ID in SAP BNAC

- **[BNAC]** The "requested" information of fulfillment line items, `purchaseOrder`, `purchaseOrderLineItem` and
    `operatorEquipmentId`, is moved under `requested`

**What's new:**

- **[API]** [Implicit discovery](cloud-documentation.md#implicit-discovery) and the implicit
    [shell](cloud-documentation.md#implicit-shell-registry) and
    [submodel](cloud-documentation.md#implicit-submodel-registry) registries follow your [ABAC](cloud-abac.md)
    policies
- **[BNAC]** Automatic matching per **ID Link** - line items that specify the ID Link are matched (in automatic mode)
    to shells by their `globalAssetId` property. Purchase-order-based matching remains as a fallback / secondary
    strategy. See [Matching shells](cloud-bnac-fulfillment.md#matching-shells).
- **[BNAC]** Automatic matching per **Partner ID** extension - a shell containing the
    `twinsphere.io/bnac/partner-id` extension will match only to that specified partner. With more than one partner
    configured, only shells that name the partner are matched automatically (shells without the extension can still
    be pinned). See [Matching shells](cloud-bnac-fulfillment.md#matching-shells).
- **[BNAC]** **Handover documentation language filtering** - see
    [Document languages](cloud-bnac-fulfillment.md#document-languages).
- **[BNAC]** **Supported submodels only** - a delivery sends only the submodels SAP BNAC imports: Digital Nameplate
    V3.0 (otherwise V2.0), Handover Documentation V2.0 (otherwise V1.2) and Technical Data V2.0. See
    [Data requirements](cloud-bnac-fulfillment.md#data-requirements).
- **[BNAC]** In addition to errors, fulfillment line items now support **warnings** as well, listed in `warnings` property.
    See [Warnings](cloud-bnac-fulfillment.md#warnings).
- **[BNAC]** **Configuration in the Manage UI** - configure SAP BNAC, set the credentials and validate the connection
    under **Settings** → **SAP BNAC** of your tenant. See
    [Configure in the Manage UI](cloud-bnac-fulfillment.md#configure-in-the-manage-ui).
- **[BNAC]** **Configuration validation** - `POST /bnac/configuration/validate` checks the stored configuration and
    credentials against SAP BNAC (read-only), with an outcome for each step and partner. See
    [Validate the configuration](cloud-bnac-fulfillment.md#validate-the-configuration).

**Fixes:**

- **[BNAC]** **Documentation delivery** - your customer now receives the equipment's documents with their files.
    Every document of the equipment and every version of it are shared with the partner; before, the files were not
    attached and the documents were not shared.
- **[BNAC]** Rejected credentials and a refused import fail early instead of after a timeout

---

## Cloud 1.31

*Released on 16-Oct-2026*.

**Breaking changes:**

- **[ManageAPI]** The page size parameter of the audit trail endpoint
    (`GET /api/v1/organizations/{organizationId}/audit-trail`) is renamed from `pageSize` to `limit`, in line
    with all other paged endpoints. A request that still sends `pageSize` gets the default page size

**What's new:**

- **[ManageUI]** New **tenant UI** section: open a tenant from the organization overview to see one of following pages:
    - **Overview**: the tenant's details with a connect guide
    - **Statistics**: charts of the shells, submodels, concept descriptions and files of the tenant, and of its
      data and file storage over time. Pick a time range from 24 hours to 5 years or set your own, zoom into the
      charts, download the data as CSV, and share a view as a link
    - **Shells**: basic view of all shells of the tenant
    - **Queries**: run AAS Query Language queries against the shells or submodels of the tenant, starting from
      the examples of the IDTA specification
- **[ManageUI]** New **My Tenants** page: users who only have tenant roles land on the tenants they can access,
    instead of the organization-level pages
- **[ManageAPI]** Tenant administrators can manage the role assignments of the tenants they administer, and read
    the users, user groups and service accounts of the organization, see
    [Roles](management-roles.md#permission-matrix)
- **[Resolver]** The Manage UI has a setup wizard for the two common cases, mapping asset IDs or AAS IDs to a
    tenant, and labels each prefix as an AAS ID or asset ID prefix, see [ID Resolver](management-resolver.md)
- **[SphereAPI]** The [DCC Connector](cloud-dcc-connector.md) links the created submodel to a shell given in the
    new `aasIdentifier` form field. Access is now checked with [ABAC](cloud-abac.md), like the VDI 2770 Connector
- **[API]** New [Query Language](cloud-documentation.md#twinsphere-extensions) fields for shells and submodels:
    `kind` (submodels only), `category`, `administration.version`, `administration.revision`,
    `administration.templateId`, `displayName` and `description`. These are twinsphere extensions, not part of
    the AAS specification
- **[API]** Faster [Query Language](cloud-documentation.md#query-language) filters with `$contains`,
    `$ends-with` and `$regex` on shell IDs, global asset IDs and submodel IDs
- **[SphereAPI]** The [Statistics](cloud-statistics.md) response tells when statistics were last collected
    (`lastCollectedAt`)

**Fixes:**

- **[API]** The [Query Language](cloud-documentation.md#query-language) operators `$contains`, `$starts-with`
    and `$ends-with` match `%`, `_` and `\` literally. Before, `%` and `_` acted as wildcards, so for example
    `pump_01` also matched `pumpA01`
- **[API]** An AASX export (`GET /serialization`) with a file reference that cannot be resolved, for example to
    a file of another tenant, is answered with `400 Bad Request` instead of `500 Internal Server Error`
- **[ManageAPI]** User IDs starting with `group@` are refused with `400 Bad Request` when inviting a user,
    because they are reserved for user groups
- **[ManageUI]** Users who signed up but were not invited to an organization yet see the "No organization
    assigned" page with the ID to give to an organization owner, instead of a sign-in error
- **[ManageUI]** After signing in again, users return to the page they were on instead of a page of raw data

---

## Cloud 1.30

*Released on 30-Sep-2026*.

**Breaking changes:**

- **[PushService]** The SAP BNAC push target (`sap-bnac`) is removed and replaced by
    [SAP BNAC Fulfillment Service](cloud-bnac-fulfillment.md). The connection settings and credentials of an
    existing `sap-bnac` target are moved to the BNAC configuration automatically. Its authorization group
    cannot be moved, because it now belongs to a partner: add it to that partner with `PUT /bnac/configuration`.
    Push jobs for the `sap-bnac` target that had not finished are marked `failed`
- **[Events]** (experimental) The MQTT message contract changed. Messages are now a small, uncompressed
    notification instead of a gzipped envelope carrying the entity. The `payload` field is gone; read the
    current state over the REST API using the identifier from the topic. A new `eventId` field supports
    duplicate detection, see [Events](cloud-events.md#message-contract)
- **[Events]** (experimental) Submodel publishing is now opt-out instead of opt-in — the
    `publish.submodels.semanticIds` allow list is replaced by `publish.submodels.blockedSemanticIds`, and any
    existing configuration is discarded. **Expect a higher event volume**: every submodel change is published
    unless you block it, including submodels that carry no semantic ID, see
    [Events](cloud-events.md#configuration)

**What's new:**

- **[BNAC]** (experimental) New [SAP BNAC Fulfillment Service](cloud-bnac-fulfillment.md) — answers the
    equipment requests your customers send you in SAP Business Network Asset Collaboration with the shells and
    submodels in your tenant, automatically or step by step through the API
- **[Events]** (experimental) Events are now published within seconds of a change instead of after up to
    several minutes, see [Events](cloud-events.md)
- **[SphereAPI]** New [VDI 2770 Connector](cloud-vdi2770-connector.md) endpoint for converting VDI 2770
    documentation packages into Handover Documentation 2.0 submodels, including the documents they contain
- **[Search]** Faster building of the search index

**Fixes:**

- **[API]** [Query Language](cloud-documentation.md#query-language) results no longer contain the shell and
    submodel twinsphere uses internally for monitoring, in line with all other read endpoints
- **[API]** A request with an HTTP method an endpoint does not support is answered with
    `405 Method Not Allowed` instead of `500 Internal Server Error`

---

## Cloud 1.29

*Released on 15-Jul-2026*.

**What's new:**

- **[Licensing]** Organization and user-bound licensing, see [Licensing](management-licensing.md)
- **[Quotas]** Quota and limit protection to enforce correct usage patterns and prevent accidental
    growth, see [Quotas and limits](quotas-and-limits.md)

---

## Cloud 1.28

*Released on 29-Jun-2026*.

**Breaking changes:**

- **[Deprecation]** Removed obsolete, superseded features:
    - OAuth2 **machine clients** — replaced by [service accounts](id-service-accounts.md) managed via the Manage API
    - Dedicated **Viewer user** account — replaced by twinsphere ID users
- **[Deprecation]** Filter Queries (`POST /filter/shells`) are deprecated — please use the AAS
    [Query Language](cloud-documentation.md#query-language) instead
- **[ManageAPI]** API documentation UI switched from Swagger to Scalar — the Swagger UI at
    `manage.twinsphere.io/swagger` is now served as Scalar UI at `manage.twinsphere.io/scalar`
- **[PushService]** SAP BNAC (experimental): Handover Documentation V2.0 is now pushed natively instead of
    being converted to V1.2

**What's new:**

- **[ManageUI]** New twinsphere **Manage UI** — a web interface for organization-level data: users, groups,
    service accounts and role assignment, see [Management](management-overview.md)
- **[Resolver]** New **AAS ID Resolution** — twinsphere platform central ID resolver for registering rules in which
    organization / tenant the data for a certain AAS or Asset ID can be found
- **[PushService]** SAP Business Network Asset Collaboration (SAP BNAC) - support for Handover Documentation V2.0
    and sharing equipment via BNAC Authorization Groups
- **[ManageAPI]** Tenant data endpoint now returns tenant **metadata** (display name, region, status, …) and
    **feature flags** (change events, search, semantic connector, viewer)
- **[ABAC]** Check endpoint now accepts `$ANONYMOUS` to preview anonymous access and validates that a given
    principal actually exists

---

## Cloud 1.27

*Released on 18-May-2026*.

**Breaking changes:**

- **[API]** AASX package import now requires AAS 3.1 XML namespace (`https://admin-shell.io/aas/3/1`).
    Packages using the AAS 3.0 namespace (`https://admin-shell.io/aas/3/0`) will be rejected during import
    with a namespace mismatch error. Re-export affected packages from their source tool in AAS 3.1 format
    before importing.
- **[API]** Swagger/OpenAPI documents have been updated to reflect the AAS 3.1 specification. Browsers may
    serve a cached version of the old document — clear the browser cache if the Swagger UI shows outdated
    schemas or endpoints.

**What's new:**

- **[API]** AAS 3.1 full metamodel support
- **[API]** AAS 3.1 [Query Language](cloud-documentation.md#query-language) — structured JSON queries
    for shells and submodels with cross-entity filtering
- **[API]** AAS 3.1 asynchronous bulk operations for shell descriptors (Registry API)
- **[API]** AAS 3.1 search asset links via Discovery API
- **[API]** AAS 3.1 full API update for all minor specification changes up to the latest v3.1.2
- **[API]** Referable file path validation enforcement and improved validation messages
- **[ManageAPI]** Audit trail for organization management operations
- **[PushService]** SAP Business Network Asset Collaboration (SAP BNAC) push target (experimental)
- **[General]** Engineering blog available at [https://blog.twinsphere.io](https://blog.twinsphere.io)
- **[General]** Status page available at [https://status.twinsphere.io](https://status.twinsphere.io)

---

## Cloud 1.26

*Released on 26-Mar-2026*.

- **[SphereAPI]** Introduced Statistics API endpoint for retrieving historical timeseries data about statistics,
    see [Statistics](cloud-statistics.md) for more information

---

## Cloud 1.25

*Released on 09-Mar-2026*.

- **[Security]** Introduced [Attribute-Based Access Control (ABAC)](cloud-abac.md) for fine-grained authorization
    of Shells, Submodels and Files based on security attributes

---

## Cloud 1.24

*Released on 02-Feb-2026*.

- **[Security]** Dropped Basic Authentication as announced in [Cloud 1.21](#cloud-121) release
- **[DevOps]** Internal optimizations regarding automation and stable operations

---

## Cloud 1.23

*Released on 14-Jan-2026*.

- **[ManageAPI]** Added [User registration](id-registration.md)
- **[RBAC]** organization-owner role now cascades and grants administrative rights in tenants of that organization
- **[Events]** Configurable event publishing as a performance improvement
- **[DevOps]** Internal optimizations regarding automation and stable operations

---

## Cloud 1.22

*Released on 24-Nov-2025*.

- **[DevOps]** Internal optimizations regarding automation and stable operations

---

## Cloud 1.21

*Released on 04-Nov-2025*.

- **[Files]** Added [File Filter Query API](cloud-file-filter-queries.md) which leverages the recently introduced
    metadata of twinsphere files for filtering
- **[Files]** Moved file interface (/files) from TwinAPI to SphereAPI service
- **[SphereAPI]** New experimental DCC endpoint for converting digital calibration certificate XML documents into
    Digital Quality Document submodels
- **[ManageAPI]** Introduced [user groups](management-overview.md) for more convenient user management
- **[Bugfix]** Fixed idShort path resolving for list elements

!!! attention "File endpoints have moved"  
    They are currently marked as deprecated on the Twin service and will be completely removed there soon.  
    Please make necessary adjustments and only use file operations of the Sphere service from now on (same behavior):  
    *https://{tenant-base-url}/sphere/api/{version}/files*

!!! attention "Deprecation of Basic Auth"
    Our support of Basic Auth will end with this calendar year.  
    The reason is that twinsphere's authorization model is based on [twinsphere ID](id-overview.md) and does not
    support Basic Auth.  
    If you still use Basic Auth, please get in touch with us to help you to use twinsphere ID with user
    and service accounts instead.

---

## Cloud 1.20

*Released on 23-Oct-2025*.

- **[Files]** Automatic capture of metadata on twinsphere files during file upload
- **[Files]** Data migration of existing twinsphere files to adhere to new metadata concept
- **[Files]** Introduced new file metadata API endpoints for adding even more (custom) metadata to twinsphere files

---

## Archive

### Cloud 1.19.1

*Released on 22-Oct-2025*.

- **[DevOps]** Cluster Optimization: Introduced "tiers" tenant level for an optimized resource request/limit configuration
- **[DataMgmt]** Introduced optimistic concurrency handling for most of our CRUD operations
- **[ManageAPI]**  Added /me endpoint showing organizations and tenant assignments of logged in user

### Cloud 1.19

*Released on 20-Oct-2025*.

- **[OrgMgmt]** Unified RBAC: New roles added for fine-grained authorization at the endpoint level
- **[ManageAPI]** Added role assignment endpoints
- **[ManageAPI]** Added user invite functionality to assign users to organizations
- **[ManageAPI]** Added service account functionality (with basic secret rotation)
- **[Bugfix]** Fixed /import validation to ignore File SME with empty value (was too strict before)

### Cloud 1.18

*Released on 12-Aug-2025*.

- **[IDTA]** Now supporting meta-model specification V3.0.2
- **[IDTA]** Now supporting API specification V3.0.4
- **[Push]** Added POST endpoint to sphere API for registration of new Push Targets
- **[Push]** Added new Push Target support for AASX File Servers
- **[Files]** Redesign of twinsphere's file handling including support for external file references - finally :)
    - Added support for Blob SME to the /attachment endpoints
    - Kept functionality with twinsphere file paths (TFS) in File SME for /attachment and package serialization
    - External file links are treated as such and not as files (package serialization includes link not file
      and /attachment supports blobs and TFS only)
- **[Bugfix]** Fixed encoding of location header value in operation PostSubmodel

### Cloud 1.17

*Released on 11-Jul-2025*.

- **[OrgMgmt]** Introduced organizations to group and manage users and tenants
    - Initial setup of organizations
    - Migration of all existing users to organizations
- **[OrgMgmt]** New internal Principal context service
    - Keeps the centralized info on "principals" (users and service accounts)
    - Informs about assigned organizations, tenants, roles, etc.
- **[ManageAPI]** New twinsphere Management Service
    - Public API which exposes automation endpoints for customers (for all product areas)
    - New get tenants endpoint
- **[Cloud]** New internal Cloud Automation Service
    - Used internally for tenant management and automation
- **[Security]** Established secure inter-service communication between all twinsphere services

### Cloud 1.16.1

*Released on 09-Jul-2025*.

- **[Filter]** Added further shell properties displayName, idShort and aas-id to Filter Queries

### Cloud 1.16

*Released on 13-Jun-2025*.

- **[Filter]** Introduction of Filter Queries feature

### Cloud 1.15

*Released on 24-Apr-2025*.

- **[SemConn]** Introduction of Semantic Connector feature, see [documentation](cloud-semantic-connector.md) for more
  information

### Cloud 1.14

*Released on 10-Mar-2025*.

- **[Security]** New "showcase mode" removes security layer/need for authentication on a tenant (useful for hackathons
  etc.)
- **[Docs]** Viewer Release Notes are now separated and not included anymore to these Server release notes
- **[Docs]** Updated viewer and validator pages

### Cloud 1.13

*Released on 06-Feb-2025*.

- **[Auth]** Added support for Azure Entra ID authentication federation (enabling SSO for customers)
- **[Auth]** Enhanced twinsphere ID login screen with twinsphere branding (logo, colors, ...)
- **[API]** Introduced content Modifier $value for a value only representation of submodels / submodel elements
- **[API]** Extended the SM repository with an [optional kind filter](cloud-documentation.md#enhanced-get-submodels)
  enabling querying of templates or instances only
- **[Push]** Introduced push feature for pushing shells, submodels & concept descriptions to configurable targets
    - Currently only Azure blob storage targets supported (MVP)
    - more target types to be added soon (like remote shell/submodel repositories)
- **[Docs]** Added [technical documentation on twinsphere ID](cloud-auth.md)
- **[Docs]** Documented reason and workaround for creation of invalid package files by [AASX
  serialization](cloud-documentation.md#serialization)
- **[Bugfix]** Prevented returning status code 500 on not decodable twinsphere file paths on file GET, PUT, DELETE
  endpoints

### Cloud 1.12

*Released on 28-Nov-2024*.

- **[Viewer]** Authentication by twinsphere ID
    - Basic Auth was removed and replaced by a login button (twinsphere ID user needed)
    - Initial default user created for every tenant
- **[API]** Content modifier $metadata, $reference and $path are now fully available
- **[Search]** Enhanced security by filtering undesired requests
- **[Auth]** Added branding to twinsphere ID login screen and emails
- **[Viewer]** Redesigned app navigation
- **[Bugfix]** Input parameter(s) assetIds of following endpoints GET /lookup/shells and GET /shells now only accepts
  valid JSON of type specificAssetId as specified (accepted direct assetId value before)
- **[Bugfix]** Adapted viewer to respect input format serialization of assetIds Parameter(s) for discovery endpoint GET
  /lookup/shells

### Cloud 1.11.1

*Released on 07-Nov-2024*.

- **[Bugfix]** Viewer now correctly displays internal segments of time series submodels

### Cloud 1.11

*Released on 06-Nov-2024*.

- **[API]** Introduction of API-Endpoints to interact with submodels on submodel element level (CRUD)
    - Please be aware that change events will not yet be fired when changes on element level take place.
- **[API]** Removed SM-Superpaths for now due to Issue #260 · admin-shell-io/aas-specs-api

### Cloud 1.10.1

*Released on 29-Oct-2024*.

- **[Viewer]** Added rendering of Entity and RelationshipElement types to generic view enabling display of BoM submodels

### Cloud 1.10

*Released on 09-Oct-2024*.

- **[Auth]** Added the possibility for twinsphere ID human users to login to twinsphere's Swagger UI
- **[Security]** Introduced Patch & Update Management Process to keep all component up to date

### Cloud 1.9.4

*Released on 12-Sep-2024*.

- **[Search]** Added complete end-to-end example for building a search based UI and pagination example in docs
- **[Search]** Introduced language specific indexing, increased indexing performance and optimized of index disk size

### Cloud 1.9.3

*Released on 11-Sep-2024*.

- **[DevOps]** Moved all twinsphere production cloud (shared) tenants to a dedicated kubernetes cluster

### Cloud 1.9.2

*Released on 28-Aug-2024*.

- **[Search]** We added the real names of the properties in all available languages and the unit of the value from the
  linked concept description to the collection object
- **[Bugfix]** /serialization now complies to the specified file name convention by naming the aas-spec file inside a
  created package /aasx/data.{xml|json}

### Cloud 1.9.1

*Released on 13-Aug-2024*.

- **[API]** Introduction of proprietary Implicit Shell Registry for on-the-fly generation of basic shell descriptors
  based on existing shell repo data
- **[API]** Introduction of proprietary Implicit Submodel Registry for on-the-fly generation of basic submodel
  descriptors based on existing submodel repo data
- **[API]** Made some input params optional for GET /shell-descriptors (assetIds) and GET /lookup/shells (assetKind and
  assetType)
    - see [Registry-Lookup should not expect assetKind and assetType as mandatory input - Issue #298 -
    admin-shell-io/aas-specs-api (github.com)](https://github.com/admin-shell-io/aas-specs-api/issues/298)
    - see [Discovery-Lookup not consistently specified in Part 2 and OpenAPI spec- Issue #301 -
    admin-shell-io/aas-specs-api (github.com)](https://github.com/admin-shell-io/aas-specs-api/issues/301)

### Cloud 1.9

*Released on 07-Aug-2024*.

- **[Bugfix]** /import now ignores package thumbnails. Instead default thumbnails of assets are used.
- **[Security]** Introduced vulnerability & patch level scanning
- **[Search]** Extended search index now supports user-defined aggregations on Properties and MultiLanguageProperties of
  Technical Data submodel
- **[Auth]** Introduction of OAuth2 JWT authentication (in addition to Basic Auth)
    - based on a *twinsphere ID* identity provider using Azure Entra ID
    - make it possible to use machine identity login with OAuth2 client credentials grant
    - server swagger UI now accepts an JWT token to authenticate (human login via client credentials grant)
- **[Auth]** Introduction of mandatory role based authorization for the server (RBAC)
    - added "reader" and "contributor" roles
    - in case of basic auth usage, the granted authorization is "contributor". This enables the the further usage of
    all server api endpoints
- **[Security]** Enabled twinsphere ID security logging

### Cloud 1.8

*Released on 18-Jul-2024*.

- Added logging of all access to key store
- Introduction of twinsphere's search feature
    - First index on type shell classifications of technical data submodels available (more to follow)
    - New API endpoint /search for posting MongoDB queries based on available indexes
- Change Events are now an optional tenant feature and deactivated by default (opt-in, saves resource costs)

### Cloud 1.7

*Released on 23-May-2024*.

- Introduction of File Repository for management of files (endpoints /api/v3.0/files…)
    - Files are identified by a so called twinsphere File Path which is valid in the context of a twinsphere tenant
    - Files can be referenced by shells or submodels using their twinsphere File Path
- Adaption of existing file endpoints
    - DELETE /attachment and DELETE /thumbnail
        - now only remove file references from SM/AAS
        - Deletion of file itself is only possible via DELETE /files (attention: no check for existing references)
    - PUT /attachment and PUT /thumbnail
        - Upload new file and update reference with its new twinsphere File Path
        - Former referenced file stays unchanged and its twinsphere File Path is still valid
    - GET /serialization for AASX packages
        - Packs file which can be found and ignores invalid twinsphere File Paths (non-existing files)

### Cloud 1.6

*Released on 22-Apr-2024*.

- New optional query parameter in GET /shells enables filtering by asset type (e.g. only type shells)
- Restriction of endpoints with pagination to return a maximum of 250 list elements each (limit parameter)
- [Bugfix] Endpoints with pagination now no longer return a cursor attribute in the PagingMetadata object when the end
  of the result has been reached.

### Cloud 1.5.1

*Released on 15-Apr-2024*.

<!-- markdownlint-disable no-inline-html -->

- Introduction of “friendly” tenant names in the URLs: <tenant-name>.cloud.twinsphere.io
    - By default, Tenant was accessible via a maximum 6-character <tenant-tag>
    - Alternatively, now any <tenant-name> can be assigned to the URL
    - When using such a <tenant-name>, the previous <tenant-tag> URL remains temporarily accessible until 10-May-2024
- [Bugfix] /serialization now also generates valid AASX packages in the case of AAS/SM without referenced files

<!-- markdownlint-enable no-inline-html -->

### Cloud 1.5

*Released on 09-Apr-2024*.

<!-- markdownlint-disable no-inline-html -->

- Accessibility of the twinsphere Server API under new domain <tenant-tag>.cloud.twinsphere.io
    - Previous URL <tenant-tag>.aas.conplement.cloud remains temporarily accessible until 10-May-2024
- AAS Registry Service
    - Multiple independent instances can be used, each with a separate database
    - Optional service, must first be set up by the twinsphere team under a freely selectable instance name
    - API accessible at <tenant-tag>.cloud.twinsphere.io/{instance}/api/v3.0/shell-descriptors
- Discovery Service
    - Multiple independent instances can be used, each with a separate database
    - Optional service, must first be set up by the twinsphere team under a freely selectable instance name
    - API accessible at <tenant-tag>.cloud.twinsphere.io/{instance}/api/v3.0/lookup/shells
    - Runs in parallel to “implicit discovery”, which enables a lookup of all assets/AAS contained in the AAS repository
    (“DiscoveryRead”)
- [Bugfix] Preflight with direct API access from the browser now possible without any problems

<!-- markdownlint-enable no-inline-html -->

### Cloud 1.4

*Released on 7-Mar-2024*.

- Separation of the submodel repository and conversion of the SM repo superpaths to the original root paths
    - Original SM repo superpaths are still temporarily available via redirects
- Introduction of referable file paths to reuse uploaded files and avoid file duplicates
- HTTP Access Headers of the API now allow access from any Origins (Access-Control-Allow-Origin: *)
    - Facilitates the direct integration of the twinsphere API into frontend applications

### Cloud 1.3.1

*Released on 15-Mar-2024*.

- Gzip compression of the message payload of the change events
    - Allows the transport of larger submodels beyond the Azure Event Grid MQTT message size limit of 512kB
    - For usage and notes see [Events](cloud-events.md#topics-message-contracts-and-qos)
- Update of the aas-core-works metamodel to v1.0.1
    - [Bugfix] for Origin URL in packaging (see [release aas-package3-csharp
    1.0.1](https://github.com/aas-core-works/aas-package3-csharp/releases/tag/v1.0.1))
    - relevant for validation of the metamodel (see [release aas-core3.0-csharp
    1.0.1](https://github.com/aas-core-works/aas-core3.0-csharp/releases/tag/v1.0.1))

### Cloud 1.3

*Released on 13-Mar-2024*.

<!-- markdownlint-disable no-inline-html -->

- Event mechanism for cyclical information about changes to AAS & SM (experimental)
    - For setup and usage please refer to [Events](cloud-events.md)
    - Payload of the event contains changed state of the changed AAS /SMs
- [Bugfix] GET /shells/<aasId>/submodels now returns none instead of incorrectly all available SMs for shells without
  SMs

<!-- markdownlint-enable no-inline-html -->

### Cloud 1.2.1

*Released on 28-Feb-2024*.

- [Bugfix] Fixed GetThumbnail operation for existing thumbnails (no more 404 "Document mapping was not found..." )

### Cloud 1.2

*Released on 27-Feb-2024*.

- Introduction of a change log
    - Logging of any creation, modification and deletion of AAS and SM
    - Purely internal function required by the change events mechanism
- Job Scheduler component “Weaver”
    - Necessary structures for setting up regularly running jobs
    - e.g. in preparation for the change events mechanism
- Change Log Cleanup Job
    - Regularly cleans up the change log and thus saves storage costs
- Extension of internal service monitoring
- Improved validation by updating to the latest metamodel aas-core3.0-csharp v1.0
- [Bugfix] Prevention of multiple output of file attachments during serialization
- [Bugfix] Exclusive inclusion of referenced concept descriptions in serialized AASX packages
- [Bugfix] Extent modifier now only filters blobs and no more Base64 strings (“StatusValue” bug)
- [Bugfix] AASX package serialization no longer returns a 404 error code for assets without thumbnail

### Cloud 1.1.3

*Released on 15-Feb-2024*.

- [Bugfix] Fixed missing query param assetIds for API endpoint /shells/$references

### Cloud 1.1.2

*Released on 12-Feb-2024*.

- [Bugfix] /serialization now produces correct results for request on only AAS- or SM-IDs
- [Bugfix] a revised swagger.json now also enables automated client generation with NSwag

### Cloud 1.1.1

*Released on 07-Feb-2024*.

- [Bugfix] Correction of our monitoring components (only internal)

### Cloud 1.1

*Released on 15-Feb-2024*.

- Serialization interface to output specific asset administration shells and submodels in the desired format
    - Return formats include JSON, XML and AASX
    - Realizes the download of AASX packages, including those that only (should) contain a subset of SMs
    - Returned either with or without concept descriptions
- Pagination for page-by-page retrieval of list data
    - All GET operations that can potentially return larger data sets have been equipped with pagination
- Extent modifier for filtering BLOB elements for certain requests
    - Binary data embedded in submodels does not have to be retrieved/serialized if required
- Content modifier $metadata
    - Only returns meta information of an element, not its value.
- Content modifier $reference
    - Only returns the reference to found elements
- Content modifier $path
    - Returns the idShort of the requested element and a list of idShort paths to subordinate elements.

### Cloud 1.0.2

*Released on 16-Jan-2024*.

- [Bugfix] Spec-compliant result objects are now returned for unsuccessful API requests
- [Bugfix] API now supports Base64URL-encoded identifiers with and (new) also without padding
    - See [Base64 with padding or not - Issue #42 - admin-shell-io/aas-specs-api
    (github.com)](https://github.com/admin-shell-io/aas-specs-api/issues/42)
    - Usage note: When using in Swagger, please specify the padding characters (=) non-url-encoded if required, as this
    client performs url-safe-encoding anyway - it is best to omit them altogether.

### Cloud 1.0

*Released on 22-Dez-2023*.

- Creation and deletion of submodel references in an existing AAS
- Concept Description Repository
    - Create, modify, delete and retrieve concept descriptions
- Import endpoint now also processes the concept descriptions of an AASX package
- [Bugfix] POST/PUT methods produce an error 500 with invalid JSON (e.g. only {}) in case of an error

### Cloud 0.4

*Released on 12-Dez-2023*.

- Creation, modification and deletion of asset administration shells
- Retrieving and changing the asset information of an AAS
- Creation, modification and deletion of submodels
- Modification and deletion of thumbnails and other files/documents

### Cloud 0.3.4

*Released on 10-Nov-2023*.

- [Bugfix] Optional XML prolog in aas-spec file within AASX package now possible

### Cloud 0.3.3

*Released on 07-Nov-2023*.

- [Bugfix] Sphere import endpoint does now overwrite shell/submodel data.

### Cloud 0.3.2

*Released on 06-Nov-2023*.

- [Bugfix] return pageable at GetAllSubmodellReferences
- Enhanced Swagger API documentation

### Cloud 0.3

*Released on 31-Oct-2023*.

- AASX Import (Part 2: without Concept Descriptions)
    - Included AAS, submodels and files are imported
    - Currently no processing of concept descriptions
- Discovery from globalAssetId or specificAssetId to aasId (for QR code resolution)
- Retrieval of AAS, submodels, thumbnails and other files/documents

### Cloud 0.2

*Released on 20-Oct-2023*.

- Basic Auth for (initially simple) access protection of the API
- Upload and retrieval of AAS
- Import AASX package (part 1: processing of AAS and SM only)
    - Proprietary endpoint for upload via SDK

### Cloud 0.1

*Released on 09-Oct-2023*.

- Architecture of the platform
- Automation of the infrastructure as infrastructure-as-code
- Setting up build servers and CI/CD pipelines
<!-- markdownlint-enable no-emphasis-as-heading -->
