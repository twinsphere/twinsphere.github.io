# API Documentation

This documentation complements the [Swagger UI of our
API](https://conplement.cloud.twinsphere.io/twin/swagger/index.html) and contains additional information and
background to the endpoints.

## API Versioning

twinsphere supports API versions `v3`, `v3.0`, and `v3.1`. All three route to the same implementation
and are functionally identical. Clients should prefer `v3` in their base URL — this always points to the
latest supported minor version.

## API Base and Documents

The Twin API (the AAS repository, registry, discovery and query endpoints) is served under the base
`https://{twinsphereTenantURL}/twin/api/v3`, a registry or discovery instance under
`https://{twinsphereTenantURL}/twin/{instance}/api/v3`.
The proprietary Sphere API is served under `https://{twinsphereTenantURL}/sphere/api/v1`. It holds the twinsphere
features that are not part of the IDTA API, for example the [file repository](#file-repository), the
[AASX import](#import) and the [search](cloud-search.md). [Proprietary Features](cloud-proprietary-features.md) lists
them all, together with the extensions the Twin API offers beyond IDTA, such as the implicit registries.

Paths that start with `/twin` or `/sphere` are relative to the tenant URL. All other paths in this documentation
are relative to the base their section describes, for example `GET /shells` stands for
`GET https://{twinsphereTenantURL}/twin/api/v3/shells`, and `GET /bulk/status/{handleId}` of a standard registry for
`GET https://{twinsphereTenantURL}/twin/{instance}/api/v3/bulk/status/{handleId}`.

Each API has an OpenAPI document next to its base, and a second one for code generators (see
[Client Generation](cloud-client-generation.md)):

| API        | Document                      | Document for client generators        | Swagger UI                   |
|------------|-------------------------------|---------------------------------------|------------------------------|
| Twin API   | `/twin/api/v3/openapi.json`   | `/twin/api/v3/openapi-codegen.json`   | `/twin/swagger/index.html`   |
| Sphere API | `/sphere/api/v1/openapi.json` | `/sphere/api/v1/openapi-codegen.json` | `/sphere/swagger/index.html` |

The Twin document describes the repository base and the instance bases and names `/twin` as its server.
`GET /twin/api/v3/description` and the description of each instance point to it with `Link` headers
([RFC 8631](https://www.rfc-editor.org/rfc/rfc8631)): `rel="service-desc"` for the document, `rel="service-doc"` for
the Swagger UI.

## IDTA Profiles

The Twin API implements the service profiles (SSP) of the IDTA specification
[Part 2 (v3.1.3)](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.1.3/http-rest-api/service-specifications-and-profiles.html).
`GET /twin/api/v3/description` lists the profiles of the repository base, and
`GET /twin/{instance}/api/v3/description` those of a registry or discovery instance.

The profiles of the repository base, with their SSP numbers in parentheses (for example, Read (002) is SSP-002):

| Service                        | Profiles                                                                 |
|--------------------------------|--------------------------------------------------------------------------|
| AAS Repository                 | Full (001), Read (002), Query (003)                                      |
| Submodel Repository            | Full (001), Read (002), Template (003), Template Read (004), Query (005) |
| Concept Description Repository | Full (001)                                                               |
| AAS Registry (implicit)        | Read (002), Minimal Read (005)                                           |
| Submodel Registry (implicit)   | Read (002)                                                               |
| Discovery (implicit)           | Read (002)                                                               |

The profiles of an instance base:

| Service           | Profiles                                               |
|-------------------|--------------------------------------------------------|
| AAS Registry      | Full (001), Read (002), Bulk (003), Minimal Read (005) |
| Submodel Registry | Full (001), Read (002), Bulk (003)                     |
| Discovery         | Full (001), Read (002)                                 |

The Twin API serves every operation of the profiles it declares. The few operations twinsphere does not support yet
return `501 Not Implemented`, the status IDTA defines for functionality a server does not support:

- the invocation of an Operation (`…/invoke`, `…/invoke-async`, `…/operation-status/…`, `…/operation-results/…`)
- the `PATCH` operations, also through a shell: `PATCH /submodels/{submodelIdentifier}` and
  `PATCH …/submodel-elements/{idShortPath}`, each also with `/$metadata` and `/$value`

The queries of concept descriptions and descriptors (`POST /query/concept-descriptions`, `/query/shell-descriptors`,
`/query/submodel-descriptors`) return `501 Not Implemented` as well, so their query profiles are not declared yet.

### Deviations and Extensions

Where the Twin API knowingly behaves differently from the IDTA specification, its OpenAPI document marks the operation,
response or parameter with `x-twinsphere-deviation` and gives the reason. What it offers in addition to IDTA, for example
the `assetKind` filter of `GET /shells`, is marked with `x-twinsphere-extension`. The Swagger UI shows both below the
operation.

---

## Discovery

### Implicit Discovery

We have introduced a **proprietary comfort feature** that allows asset links to be retrieved without or in addition to
an existing "standard" discovery. Our Implicit Discovery works directly on the tenant's existing asset administration
shell repository data and creates shell descriptors on-the-fly when called.

The advantage of this feature is that all shells of your shell repository are hereby discoverable by default - without
the need of explicitly entering lookup data into a discovery. The limitation of it is that only those "local shell" are
discoverable and the quantity cannot be restricted or extended to shells of further (external) repositories. For
distributed scenarios you need to use a standard discovery.

The endpoints of our implicit discovery feature match IDTA's read service profile SSP-002 of the Discovery Service
Specification and are located at the top level of our api path:

> https://*{twinsphereTenantURL}*/twin/api/*{api_version}*/lookup/shellsByAssetLink

Access follows your [ABAC](cloud-abac.md) policies: a caller only finds the shells they may read.

### Standard ("Explicit") Discovery

Of course twinsphere also offers the official discovery service as specified. It is even possible to have multiple
instances of discoveries with different sets of shell descriptors within one tenant.

All endpoints of our discovery feature match IDTA's full service profile SSP-001 of the Discovery Service Specification
and are separated under a freely definable instance name:

> https://*{twinsphereTenantURL}*/twin/***{instance}***/api/*{api_version}*/lookup/shellsByAssetLink

In order to obtain a new discovery instance please contact our [support team](contact.md).

!!! attention "Deprecation of GET /lookup/shells"
    The previous `GET /lookup/shells` endpoint (query-parameter based) is deprecated and will
    be removed in a future release. Please migrate to `POST /lookup/shellsByAssetLink`.

---

## Shell Registry

### Implicit Shell Registry

We have introduced a **proprietary comfort feature** that allows shell descriptors to be retrieved without or in
addition to an existing "standard" shell registry. Our Implicit Shell Registry works directly on the tenant's existing
asset administration shell repository data and creates basic shell descriptors on-the-fly when called.

The advantage of this feature is that all shells of your shell repository are hereby registered by default - without the
need of explicitly entering descriptors into a registry. The limitation of it is that only local shells are retrievable
and their quantity cannot be restricted or extended to shells of further (external) repositories. For distributed
scenarios you need to use a standard registry.

You might think: What a pointless feature - after all, you are asking a twinsphere tenant where a shell is located that
is hosted by this very tenant. So the answer you'll get will always be "The shell is here with me!". However, the
advantage of this approach lies in simple client-centered use cases, where clients are able to follow the standard call
procedure (Discovery => Registry => Shell => Submodel) without you having to deal with shell registrations.

The endpoints of our Implicit Shell Registry feature correspond to the IDTA read service profile SSP-002 of the
Asset Administration Shell Registry Service Specification and are located at the top level of our api path:

> https://*{twinsphereTenantURL}*/twin/api/*{api_version}*/shell-descriptors

Access follows your [ABAC](cloud-abac.md) policies: a caller only finds the shells they may read.

### Standard ("Explicit") Shell Registry

Of course twinsphere also offers the official Asset Administration Shell Registry service as specified. It is even
possible to have multiple instances of registries with different sets of shell descriptors within one tenant.

All endpoints of our registry feature correspond to the IDTA full service profile SSP-001 and the bulk profile SSP-003
of the Asset Administration Shell Registry Service Specification and are separated under a freely definable instance
name:

> https://*{twinsphereTenantURL}*/twin/***{instance}***/api/*{api_version}*/shell-descriptors

In order to obtain such a new registry instance please contact our [support team](contact.md).

---

## Submodel Registry

### Implicit Submodel Registry

We have introduced a **proprietary comfort feature** that allows submodel descriptors to be retrieved without or in
addition to an existing "standard" submodel registry. Our Implicit Submodel Registry works directly on the tenant's
existing submodel repository data and creates basic submodel descriptors on-the-fly when called.

The advantages and limitations of this feature are analogous to those of our Implicit Shell Registry. Please refer
there.

The endpoints of our Implicit Submodel Registry feature correspond to the IDTA read service profile SSP-002 of the
Submodel Registry Service Specification and are located at the top level of our api path:

> https://*{twinsphereTenantURL}*/twin/api/*{api_version}*/submodel-descriptors

Access follows your [ABAC](cloud-abac.md) policies: a caller only finds the submodels they may read.

### Standard ("Explicit") Submodel Registry

twinsphere also offers the official Submodel Registry service as specified. Use it to register submodels from any
source, including submodels hosted outside of twinsphere.

All endpoints correspond to the IDTA full service profile SSP-001 and the bulk profile SSP-003 of the Submodel Registry
Service Specification. They are located under the same instance name as your
[Standard Shell Registry](#standard-explicit-shell-registry):

> https://*{twinsphereTenantURL}*/twin/***{instance}***/api/*{api_version}*/submodel-descriptors

The submodel registry is independent of the shell registry: submodel descriptors are not copied into or from the
`submodelDescriptors` of a shell descriptor.

In order to obtain a new registry instance please contact our [support team](contact.md).

---

## Shell Repository

### Enhanced GET /shells

In addition to the official definition, `GET /shells` takes the optional query parameter `assetKind` (`Type`,
`Instance`, `Role` or `NotApplicable`).

---

## Submodel Repository

### Enhanced GET /submodels

In addition to the official definition, `GET /submodels` takes the optional query parameter `kind` (`Instance` or
`Template`).

---

## Concept Description Repository

The repository implements the IDTA profile Full. Unlike IDTA, `GET /concept-descriptions/{cdIdentifier}` returns a
page whose `result` holds the concept description, kept for compatibility with existing clients:

```json
{
  "paging_metadata": { "cursor": "" },
  "result": [
    { "id": "https://company.com/ids/cd/manufacturer-name", "modelType": "ConceptDescription" }
  ]
}
```

The OpenAPI document records this as a deviation. `POST /query/concept-descriptions` returns `501 Not Implemented`.

---

## File Repository

twinsphere is self-sufficiently capable of hosting and managing files and documents to be referenced from any submodel
within your tenant.

### twinsphere File Paths

The key concept behind the file repository are so called 'twinsphere file paths' (tfp). This feature enables clients to
reuse and share files between shells and submodels, eliminating the need to upload the same files multiple times.

A tfp follows a fixed format/pattern, for example:
`file:/dHdpbnNwaGVyZS1maWxl/cp/18ef5516-618b-4a97-ac4b-d47f5d5ee823/thumbnail.jpg`. It follows the file URI scheme (as
requested by the specifications in advance to v3.1) and consists of a static part, the tenant name, a unique documentId,
and a file name.

This tfp cannot be generated by the client. It is created by twinsphere when uploading a file to the repository (see
[Usage](#usage-of-file-api) below) and should be (re)used in submodels when referencing a file resources.

!!! note "Please notice"
    A tfp is only valid in the context of a single tenant and is not reachable from outside this context.

### Usage of File API

twinsphere's file repository is accessible via the "files" endpoints at
`https://{twinsphereTenantURL}/sphere/api/v1/files…`

Once a file has been uploaded to the file repository it can be referenced by shells (as thumbnail) or submodels (as
attachment) using its corresponding tfp.

We recommend the following procedure:

1. `POST /files` to upload a document, tfp is returned
2. Remember the tfp and use it as File.value in submodels as required

!!! note "Please notice"
    There is currently no way to search for a tfp in the file repository, as no metadata about the file
    is stored apart from the file name - and this may not be unique in the repository.

Replacing an existing file by `PUT /files` will replace the files content while keeping its filename and tfp. So all
reference stay valid and now point to the new content.

To remove a file physically from the repository, you have to use the `DELETE /files` interface. Please be aware that
there is no check for existing references, so you may create invalid reference by deleting a file.

You can attach meta information to a twinsphere file at
`https://{twinsphereTenantURL}/sphere/api/v1/files/{tfp}/metadata` endpoint.

```json
{
  "displayName": "Document Display Name",
  "classification": "01-01",
  "attributes": [
    { "key": "external-id", "value": "1" },
    { "key": "country", "value": "germany" },
    { "key": "priority", "value": "important" }
  ]
}
```

- **displayName**: Custom name for the file.
- **classification**: Must be a valid class ID as defined in **VDI 2770**.
- **Attributes**: Custom key–value metadata. Both `key` and `value` are converted to **lower case** before they are
  stored, so `"Country"`/`"Germany"` is returned as `"country"`/`"germany"` on every later read. `displayName` and
  `classification` are stored unchanged. [Security attributes](cloud-abac.md#files) are the exception: only their
  `twinsphere.io/security-attribute/` prefix is converted to lower case, the rest of the key and the value keep
  their case.
- **Attributes Limit**: Up to 50 attributes per file.
- **Attribute Size**: Keys and values can each be up to 2048 characters.

Storing attributes in one canonical form keeps everything that compares them in agreement:
[file filter queries](cloud-file-filter-queries.md) normalize the requested attributes the same way, and file
security attributes are still recognized by their `twinsphere.io/security-attribute/` key prefix if it was written in
mixed case — otherwise they would silently be stored as ordinary metadata and leave the file unprotected.

!!! attention "Please notice"
    Keys must be unique per file **after** the conversion, so `Country` and `country` in the same request are
    rejected with `400 Bad Request`. Security attributes keep their case, so a policy matches a file exactly like it
    matches the Shell or Submodel the file belongs to.

### Adaption of standard operations

The introduction of our file repository made it necessary to adapt the behavior of standard operations working with
files:

- `DELETE /attachment` and `DELETE /thumbnail`
    - Only removes file references from SM/AAS.
    - Deletion of file itself is only possible via `DELETE /files` (see above)
- `PUT /attachment` and `PUT /thumbnail`
    - Uploads new file to repo and updates this single reference with new twinsphere File Path.
    - Former file stays unchanged, still exists on file repo and its twinsphere File Path is still valid.
    - All other references to the former file stay untouched.
- `GET /serialization` for AASX packages
    - Packs all referenced files of resolvable tfps (file exists in tenant's file repository) and ignores invalid
    twinsphere File Paths (non-existing files)

Implications of this adapted behavior:

- If you (re-)upload a thumbnail or attachment via standard endpoints all referencing shells/submodels which used the
  previous file must be updated as well to use the updated file.
- A better way to update all references of an old file is to reupload the file via PUT /files. Its filename cannot be
  changed in this way though.
- If you update the thumbnail or attachment file value/path entry in the metamodel to something that does not resemble a
  twinsphere file path (e.g., `file:/aasx/file/thumbnail.jpg`), the download of the file will no longer work.
- If you update references to a file in a single submodel element (with "PUT attachment" or "PUT thumbnail"), all other
  references will still be valid but are not updated and point to the former file.

---

## Import

An AASX package is uploaded with `POST /sphere/api/v1/import`. Its shell, submodels and concept descriptions are
created, or replace the existing ones with the same identifier. Only the first shell of the package is imported;
further shells are ignored. Access rights and quotas are checked before anything is stored. After that, each shell,
submodel and concept description is stored on its own, so an error during the import can leave part of the package
behind.

A package is considered valid if:

- Successful validation
- Exactly one shell
- Other elements are optional

If a thumbnail is required, an asset thumbnail must be provided. Package thumbnails are ignored.

Currently, there is a limitation in "[Content_Types].xml". All paths are case-sensitive and must exactly match the
folder path within the package.

---

## Serialization

### /serialization

`GET /serialization` works as specified in
[part 2 of the AAS specification (v3.1.3)](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.1.3/specification/interfaces.html#_serialization_interface_and_operations).
This is our interpretation of some of the ambiguous points:

- The included concept descriptions are those that the submodel elements of the requested submodels refer to with
  their `semanticId`.
- XML is the default. Any `Accept` value other than `application/json` or an AASX package type, including `*/*` or a
  value with parameters such as `charset`, returns XML.
- The AASX package types `application/aas+zip`, `application/asset-administration-shell-package+xml` and
  `application/asset-administration-shell-package+json` all return the same package, which stores the environment as
  JSON in `/aasx/data.json`.

<!-- markdownlint-disable code-block-style -->
!!! note
    If you use the serialization in the Swagger UI there is one problem, you cannot set the accept header in the UI. You
    have to go down to the `Responses` section and there, in the `200` section, choose the accept header value from the
    drop down and send the request. Now you will get your correct serialized shell.

    As mentioned in [this issue on github](https://github.com/swagger-api/swagger-ui/issues/9400), this is a Swagger UI
    / OpenAPI problem and can not be fixed.

    As mentioned in [this issue on github](https://github.com/swagger-api/swagger-ui/issues/5217), Swagger UI produces a
    corrupt File on using the Accept Header "*application/asset-administration-shell-package+json*". Using the API
    directly with for example Postman or CURL gives the correct File.
<!-- markdownlint-enable code-block-style -->

### File Inclusion in AASX Packages

When requesting an AASX package, files referenced within the selected
shells and submodels are automatically included in the package. There is no dedicated parameter to explicitly
include or exclude files — inclusion is determined by the content of the selected AAS and submodels.

#### Which files are included

- **Submodel File elements** — All `File` submodel elements within the selected submodels that have a valid
  twinsphere file path are resolved and included under `/aasx/suppl/` in the package, and their `value` points there.
- **Default thumbnails** — The default thumbnail of each selected shell's `AssetInformation` is included the same way
  if it has a valid twinsphere file path.

#### External links vs twinsphere file paths

- File elements with a **twinsphere file path** (e.g., `file:/dHdpbnNwaGVyZS1maWxl/cp/18ef5516-618b-4a97-ac4b-d47f5d5ee823/image.jpg`)
  are downloaded from blob storage and packed into the AASX.
- File elements with an **external URL** (e.g., `https://example.com/file.pdf`) are left as-is in the serialized
  environment metadata. The referenced file is not downloaded or included in the package.
- A file that no longer exists is left out, and its File element loses its `value` and `contentType`; a default
  thumbnail whose file no longer exists is removed.
- A path in the twinsphere file path format that is not valid for this tenant fails the request.

#### Access-restricted files (ABAC)

When ABAC security is enabled, each file's security attributes are checked before inclusion. If the requesting user
does not have sufficient permissions for a specific file:

- The original file is **not** included in the package.
- A placeholder file named `{original-filename}.access-restricted.txt` is included instead.
- The file element's `value` in the serialized environment points to the placeholder, and its `contentType` is set
  to `text/plain`.

Users with a role-based (RBAC) grant bypass file-level ABAC checks and receive all files.

### Serialization Modifiers

The modifiers `level` and `extent` and the content modifiers `$metadata`, `$value`, `$reference` and `$path` work as
specified in
[part 2 of the AAS specification (v3.1.3)](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.1.3/specification/interfaces-operation-parameters.html#SerializationModifier).
This is our interpretation of some of the ambiguous points:

- `GET /submodels/$value` and `GET /submodels/{submodelIdentifier}/submodel-elements/$value` return a page whose
  `result` holds one ValueOnly object per submodel or element; an element's object is keyed by its idShort, and
  elements without a value are left out. IDTA describes `result` as a single object for the whole page, so the
  OpenAPI document records the array as a deviation:

    ```json
    {
      "paging_metadata": { "cursor": "" },
      "result": [
        { "ManufacturerName": [ { "de": "Muster AG" }, { "en": "Muster Inc." } ] },
        { "SerialNumber": "SN-0815" }
      ]
    }
    ```

- `$value` and `$metadata` of a Capability or Operation return `400`.
- `$path` of an element that cannot have children, anything but a collection, list, entity or annotated
  relationship, returns `400`.
- The values of `level` and `extent` are case-insensitive, and an unknown value returns `400`.
- `extent` applies to every BLOB in the response at any depth, including a BLOB held as an annotation of an annotated
  relationship element or as a variable of an operation.

---

## Query Language

twinsphere implements the AAS Query Language as specified in
[part 2 of the AAS specification (v3.1.3)](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.1.3/query-language.html)
for shells (`POST /query/shells`) and submodels (`POST /query/submodels`).

!!! note
    The query language endpoints currently require role-based authorization. ABAC (Attribute-Based
    Access Control) is **not yet supported** for query endpoints — all authenticated users with the
    appropriate role can query all data in the tenant. If you rely on ABAC to restrict access to specific
    shells or submodels, be aware that the query endpoints currently bypass those restrictions. ABAC
    support for query endpoints will be added in a future release.

This is our interpretation of some of the ambiguous points:

- `$contains`, `$starts-with` and `$ends-with` are case-sensitive.
- `$regex` takes a POSIX regular expression. An invalid pattern returns `400`.

### Supported Fields

The queries support the following fields of the specification. A field reference has the form `$<root>#<attribute>`,
with the root `$sm` (submodel), `$sme` (submodel element) or `$aas` (shell).

#### Submodel Fields (`$sm`)

| Field reference                | Description                                           |
|--------------------------------|-------------------------------------------------------|
| `$sm#id`                       | Submodel identifier                                   |
| `$sm#idShort`                  | Submodel short identifier                             |
| `$sm#semanticId`               | Semantic ID (shortcut for `semanticId.keys[0].value`) |
| `$sm#semanticId.type`          | Semantic ID reference type                            |
| `$sm#semanticId.keys[N].type`  | Type of the Nth semantic ID key                       |
| `$sm#semanticId.keys[N].value` | Value of the Nth semantic ID key                      |
| `$sm#semanticId.keys[].type`   | Type of any semantic ID key                           |
| `$sm#semanticId.keys[].value`  | Value of any semantic ID key                          |

#### Submodel Element Fields (`$sme`)

| Field reference                 | Description                                           |
|---------------------------------|-------------------------------------------------------|
| `$sme#idShort`                  | Element short identifier                              |
| `$sme#value`                    | Element value                                         |
| `$sme#valueType`                | XSD value type (e.g. `xs:string`)                     |
| `$sme#language`                 | Language tag (for MultiLanguageProperty)              |
| `$sme#semanticId`               | Semantic ID (shortcut for `semanticId.keys[0].value`) |
| `$sme#semanticId.type`          | Semantic ID reference type                            |
| `$sme#semanticId.keys[N].type`  | Type of the Nth semantic ID key                       |
| `$sme#semanticId.keys[N].value` | Value of the Nth semantic ID key                      |
| `$sme#semanticId.keys[].type`   | Type of any semantic ID key                           |
| `$sme#semanticId.keys[].value`  | Value of any semantic ID key                          |

#### Shell Fields (`$aas`)

<!-- markdownlint-disable line-length -->

| Field reference                                                   | Description                                                |
|-------------------------------------------------------------------|------------------------------------------------------------|
| `$aas#id`                                                         | Shell identifier                                           |
| `$aas#idShort`                                                    | Shell short identifier                                     |
| `$aas#assetInformation.assetKind`                                 | Asset kind (`Type`, `Instance`, `Role` or `NotApplicable`) |
| `$aas#assetInformation.assetType`                                 | Asset type                                                 |
| `$aas#assetInformation.globalAssetId`                             | Global asset identifier                                    |
| `$aas#assetInformation.specificAssetIds[].name`                   | Specific asset ID name                                     |
| `$aas#assetInformation.specificAssetIds[].value`                  | Specific asset ID value                                    |
| `$aas#assetInformation.specificAssetIds[].externalSubjectId.type` | External subject ID reference type                         |
| `$aas#assetInformation.specificAssetIds[N].name`                  | Name of the Nth specific asset ID                          |
| `$aas#assetInformation.specificAssetIds[N].value`                 | Value of the Nth specific asset ID                         |
| `$aas#submodels[].type`                                           | Type of submodel reference                                 |
| `$aas#submodels[].keys[].type`                                    | Type of reference keys                                     |
| `$aas#submodels[].keys[].value`                                   | Value of reference keys                                    |

<!-- markdownlint-enable line-length -->

Where `[N]` is a zero-based index for positional access and `[]` matches any position (wildcard).

#### twinsphere Extensions

!!! warning "Not part of the AAS specification"
    The following fields are a twinsphere extension. They are not defined by the IDTA query
    language specification (IDTA-01002-3), and other AAS implementations do not support them.
    Queries that use them are not portable.

<!-- markdownlint-disable line-length -->

| Field reference                                                   | Description                                       |
|-------------------------------------------------------------------|---------------------------------------------------|
| `$sm#kind`                                                        | Modeling kind (`Instance` or `Template`)          |
| `$sm#category`, `$aas#category`                                   | Category                                          |
| `$sm#administration.version`, `$aas#administration.version`       | Administrative version                            |
| `$sm#administration.revision`, `$aas#administration.revision`     | Administrative revision                           |
| `$sm#administration.templateId`, `$aas#administration.templateId` | Identifier of the template the entity is based on |
| `$sm#displayName`, `$aas#displayName`                             | Display name text in any language                 |
| `$sm#description`, `$aas#description`                             | Description text in any language                  |

<!-- markdownlint-enable line-length -->

All operators that work on strings can be used with these fields. A `displayName` or `description`
condition matches if the text of at least one language satisfies it. Substring searches with
`$contains`, `$starts-with` and `$ends-with` on these two fields are optimized for large data sets.

Example: find all pump submodels created from a specific template:

```json
{
  "$condition": {
    "$and": [
      {"$eq": [
        {"$field": "$sm#administration.templateId"},
        {"$strVal": "https://admin-shell.io/idta/nameplate/3/0/Nameplate"}
      ]},
      {"$contains": [{"$field": "$sm#displayName"}, {"$strVal": "Pump"}]}
    ]
  }
}
```

### Error Handling

If the query is syntactically or semantically invalid, the endpoint returns HTTP 400 with an error
message describing what is wrong.

---

## Pagination

Lists are paged as specified in
[part 2 of the AAS specification (v3.1.3)](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.1.3/http-rest-api/http-rest-api.html#pagination):
`limit` sets the maximum size of a page, and `cursor` the position to continue from, which the previous page returns
in `paging_metadata.cursor`.
