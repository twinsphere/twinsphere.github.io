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
answer `501 Not Implemented`, the status IDTA defines for functionality a server does not support:

- the invocation of an Operation (`…/invoke`, `…/invoke-async`, `…/operation-status/…`, `…/operation-results/…`)
- the `PATCH` operations, also through a shell: `PATCH /submodels/{submodelIdentifier}` and
  `PATCH …/submodel-elements/{idShortPath}`, each also with `/$metadata` and `/$value`

The queries of concept descriptions and descriptors (`POST /query/concept-descriptions`, `/query/shell-descriptors`,
`/query/submodel-descriptors`) answer `501 Not Implemented` as well, so their query profiles are not declared yet.

### Deviations and Extensions

Where the Twin API knowingly answers differently from the IDTA specification, its OpenAPI document marks the operation,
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

To search for shells by asset identifiers, send a `POST` request with a list of `SpecificAssetId`
objects (`name` and `value`) in the request body. To search by global asset ID, set `name` to
`globalAssetId` (per Constraint AASd-116). Pagination is supported via `limit` and `cursor`
query parameters.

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

The submodel descriptors of a shell descriptor can also be read on their own (IDTA: superpaths), under
`/shell-descriptors/{aasIdentifier}/submodel-descriptors` and `…/submodel-descriptors/{submodelIdentifier}`.

Access follows your [ABAC](cloud-abac.md) policies: a caller only finds the shells they may read.

### Standard ("Explicit") Shell Registry

Of course twinsphere also offers the official Asset Administration Shell Registry service as specified. It is even
possible to have multiple instances of registries with different sets of shell descriptors within one tenant.

All endpoints of our registry feature correspond to the IDTA full service profile SSP-001 and the bulk profile SSP-003
of the Asset Administration Shell Registry Service Specification and are separated under a freely definable instance
name:

> https://*{twinsphereTenantURL}*/twin/***{instance}***/api/*{api_version}*/shell-descriptors

The submodel descriptors of a shell descriptor can be read and written on their own (IDTA: superpaths), under
`/shell-descriptors/{aasIdentifier}/submodel-descriptors` and `…/submodel-descriptors/{submodelIdentifier}`.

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

### Bulk Operations

Both standard registries create, replace and delete many descriptors in one request under
`/bulk/shell-descriptors` and `/bulk/submodel-descriptors` of their instance. As IDTA specifies, the request is
answered with `202 Accepted` and a `handleId`, and its `Location` header points to the status of the operation:

1. `GET /bulk/status/{handleId}` answers `200` with a `Retry-After` header while the operation runs, and `302` to
   its result once it is finished.
2. `GET /bulk/result/{handleId}` answers `204` when the operation succeeded, and `400` with the messages when it
   failed.

---

## Shell Repository

### Enhanced GET /shells

We have introduced an optional extra query parameter "assetKind" for filtering shells according to their asset kind.
Presently, the available asset kinds include:

- Instance
- Type

You can utilize this parameter within your existing /shells calls to filter based on the asset kind. If this parameter
isn't provided, all shells, regardless of their asset kind, will be returned.

Due to its optional nature, the parameter is a non-breaking extension of the standard.

### Submodels Through the Shell

The submodels of a shell can be read and written through the shell that references them (IDTA: superpaths), under
`/shells/{aasIdentifier}/submodels/{submodelIdentifier}`, with every operation below it that
[the submodel repository](#submodel-repository) offers; `PATCH` answers `501` there as well (see
[IDTA Profiles](#idta-profiles)). A request for a submodel the shell does not reference answers `404`, except for
`PUT`, see below.

- `PUT /shells/{aasIdentifier}/submodels/{submodelIdentifier}` updates a referenced submodel (`204`) and creates a
  missing one together with the reference (`201`). An existing submodel the shell does not reference answers `409`.
- `DELETE /shells/{aasIdentifier}/submodels/{submodelIdentifier}` deletes the submodel together with the reference.
  A submodel another shell references as well answers `409`, and a reference whose submodel is gone answers `404`;
  both leave everything as it was.

[ABAC](cloud-abac.md) checks the shell as well as the submodel: reading needs read access to both, a write needs
read access to the shell and write access to the submodel (delete access to delete it), and a request that adds or
removes a reference needs write access to the shell as well. The roles `organization-owner`,
`tenant-administrator`, `tenant-global-writer` and `tenant-global-reader` have read access to every shell regardless of
the ABAC policies.

In addition to IDTA, `GET /shells/{aasIdentifier}/submodels` returns the submodels of a shell as a paged list
(`limit`, `cursor`), instead of reading its `submodel-refs` and then each submodel. The list holds the submodels the
caller may read, from the first 100 submodel references of the shell.

---

## Submodel Repository

### Enhanced GET /submodels

We have introduced an optional extra query parameter "kind" for filtering submodels according to their kind. Presently,
the available kinds include:

- Instance
- Template

You can utilize this parameter within your existing /submodels calls to filter based on the kind. If this parameter
isn't provided, all submodels, regardless of their kind, will be returned.

Due to its optional nature, the parameter is a non-breaking extension of the standard.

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

The OpenAPI document records this as a deviation. `POST /query/concept-descriptions` answers `501 Not Implemented`.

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

The serialization endpoint returns an environment with the requested asset administration shells and submodels and,
unless `includeConceptDescriptions=false` is given, the concept descriptions that the submodel elements of the
requested submodels refer to with their `semanticId` (see
[part 2 of the AAS specification (v3.1.3)](https://industrialdigitaltwin.io/aas-specifications/IDTA-01002/v3.1.3/specification/interfaces.html#_serialization_interface_and_operations)).

The desired return type can be specified using the "Accept" header parameter of the request. Valid return types include

- *application/xml* (default),
- *application/json*, and
- an AASX package for *application/aas+zip*, *application/asset-administration-shell-package+xml* and
  *application/asset-administration-shell-package+json*.

Any other `Accept` value, including `*/*` or a value with parameters such as `charset`, returns XML. All three package
types return the same package, which stores the environment as JSON in `/aasx/data.json`.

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

The modifiers work as IDTA Part 2 defines them, except for the paged `$value` lists, see Value below. Each endpoint
below `/submodels/{submodelIdentifier}` also answers through the shell that references the submodel, under
`/shells/{aasIdentifier}/submodels/{submodelIdentifier}/…`; there, `…/submodel-elements/$value` takes no `extent`,
as IDTA declares. An unknown value of a modifier is answered with `400`.

#### Level Modifier

The `level` query parameter controls how deep the children of the requested element are returned:

- `deep` (default) returns all children, at every depth.
- `core` returns only the direct children: the `value` of a collection or list, the `statements` of an entity and the
  `annotations` of an annotated relationship are left out of them.

It applies to `GET /submodels`, `GET /submodels/{submodelIdentifier}`, the submodel element reads and their `$value`
and `$path`. The values are case-insensitive.

#### Content Modifier

You can use special content modifiers to get special serializations of the requested data, e.g. only the metadata of an
object.

##### Metadata ($metadata)

From IDTA Spec Part 2: *"Only metadata of an element or child elements is returned; the value is not."*

This is implemented for the following endpoints:

- `GET /submodels/$metadata`
- `GET /submodels/{submodelIdentifier}/$metadata`
- `GET /submodels/{submodelIdentifier}/submodel-elements/$metadata`
- `GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}/$metadata`

A Capability or Operation has no metadata to return, so its `$metadata` is answered with `400`.

Let us give you an example for this endpoint with the nameplate submodel.

```json
{
  "idShort": "Nameplate",
  "id": "https://company.com/ids/sm/nameplate",
  "kind": "Instance",
  "semanticId": {
    "type": "ExternalReference",
    "keys": [
      {
        "type": "GlobalReference",
        "value": "https://admin-shell.io/zvei/nameplate/2/0/Nameplate"
      }
    ]
  },
  "modelType": "Submodel"
}
```

##### Value ($value)

From IDTA Spec Part 2: *"Only the raw value of the model element is returned."* The value is serialized in the
ValueOnly format.

This is implemented for the following endpoints:

- `GET /submodels/{submodelIdentifier}/$value` returns an object keyed by the idShorts of the submodel's elements:

    ```json
    {
      "ManufacturerName": [ { "de": "Muster AG" }, { "en": "Muster Inc." } ],
      "SerialNumber": "SN-0815"
    }
    ```

- `GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}/$value` returns the value of the element, for
  example `[ { "de": "Muster AG" }, { "en": "Muster Inc." } ]` for the multi-language property `ManufacturerName`
- `GET /submodels/{submodelIdentifier}/submodel-elements/$value` returns a page whose `result` holds one object per
  element, keyed by its idShort. Elements without a value are left out:

    ```json
    {
      "paging_metadata": { "cursor": "" },
      "result": [
        { "ManufacturerName": [ { "de": "Muster AG" }, { "en": "Muster Inc." } ] },
        { "SerialNumber": "SN-0815" }
      ]
    }
    ```

- `GET /submodels/$value` returns a page whose `result` holds the ValueOnly object of each submodel

A Capability or Operation has no value, so its `$value` is answered with `400`.

!!! note
    For the two paged lists, IDTA describes `result` as a single object for the whole page. twinsphere returns an
    array of objects instead, which keeps each element or submodel apart. The OpenAPI document records this as a
    deviation.

##### Reference ($reference)

This gives you the Reference object of an object or a list of reference objects on endpoints which work with many
objects. For example the shellIds of all shells in your repository.

From IDTA Spec Part 2: *"Only applicable to Referables. Only the reference to the found element is returned; potential
child elements are ignored."*

This is implemented for the following endpoints:

- `GET /shells/$reference`
- `GET /shells/{aasIdentifier}/$reference`
- `GET /submodels/$reference`
- `GET /submodels/{submodelIdentifier}/$reference`
- `GET /submodels/{submodelIdentifier}/submodel-elements/$reference`
- `GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}/$reference`

The references are model references. The reference of an element starts with the key of its submodel, which holds the
submodel's id, followed by one key per element on the idShort path:

```json
{
  "type": "ModelReference",
  "keys": [
    { "type": "Submodel", "value": "https://company.com/ids/sm/nameplate" },
    { "type": "Property", "value": "SerialNumber" }
  ]
}
```

##### Path ($path)

From IDTA Spec Part 2: *"Returns the idShort of the requested element and a list of idShort paths to child elements if
the requested element is a Submodel, a SubmodelElementCollection, a SubmodelElementList, a AnnotatedRelationshipElement,
or an Entity."*

This is implemented for the following endpoints:

- `GET /submodels/$path`
- `GET /submodels/{submodelIdentifier}/$path`
- `GET /submodels/{submodelIdentifier}/submodel-elements/$path`
- `GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}/$path`

The paths of an element start with the element itself, for example `["Markings", "Markings.Marking01", …]` for
`Markings`. An element that cannot have children, anything but a collection, list, entity or annotated
relationship, is answered with `400`.

The return value for our Nameplate Submodel would be:

```json
[
  "URIOfTheProduct",
  "ManufacturerName",
  "ManufacturerProductDesignation",
  "ContactInformation",
  "ContactInformation.Company",
  "ContactInformation.CityTown",
  "ContactInformation.Phone",
  "ContactInformation.Phone.TelephoneNumber",
  "ContactInformation.Phone.TypeOfTelephone",
  "ContactInformation.Fax",
  "ContactInformation.Fax.FaxNumber",
  "ContactInformation.Fax.TypeOfFaxNumber",
  "ContactInformation.Street",
  "ContactInformation.Zipcode",
  "ContactInformation.AddressOfAdditionalLink",
  "ManufacturerProductRoot",
  "ManufacturerProductFamily",
  "OrderCodeOfManufacturer",
  "ProductArticleNumberOfManufacturer",
  "Markings",
  "Markings.Marking01",
  "Markings.Marking01.MarkingName",
  "Markings.Marking02",
  "Markings.Marking02.MarkingName",
  "Markings.Marking03",
  "Markings.Marking03.MarkingName"
]
```

#### Extent Modifier

Only applicable to BLOB elements.

The "extent" parameter controls whether embedded data is returned in base64 format or not. By default, if the parameter
is not provided, no embedded data is returned. The possible values are `withBlobValue` and `withoutBlobValue`
(default), case-insensitive.

There are only a few submodels that have BLOBs inside. But we can give you a general example of how the result with this
modifier will look like. The name of the BLOB is "Library".

Please note that this modifier is given as a query parameter on the endpoints.

This is implemented for the following endpoints:

- `GET /submodels?extent=`
- `GET /submodels/{submodelIdentifier}?extent=`
- `GET /submodels/{submodelIdentifier}/submodel-elements?extent=`
- `GET /submodels/{submodelIdentifier}/submodel-elements/{idShortPath}?extent=`
- the `$value` of these endpoints

The modifier applies to every BLOB in the response, at any depth, including a BLOB held as an annotation of an
annotated relationship element or as a variable of an operation.

`withoutBlobValue`

```json
{
    "Library": {
        "contentType": "application/octet-stream"
    }
}
```

`withBlobValue`

```json
{
    "Library": {
        "contentType": "application/octet-stream",
        "value": "VGhpcyBpcyBteSBibG9i"
    }
}
```

---

## Query Language

twinsphere implements the AAS Query Language as defined in the IDTA-01002-3 v3.1.1 specification. This feature
allows you to query shells and submodels using structured JSON queries with support for filtering by any
combination of shell, submodel, and submodel element attributes.

### Endpoints

#### Query Submodels

`POST /query/submodels`

Returns submodels matching the query condition.

#### Query Shells

`POST /query/shells`

Returns asset administration shells matching the query condition.

Both endpoints accept the same query language syntax and support the same operators.

!!! note
    The query language endpoints currently require role-based authorization. ABAC (Attribute-Based
    Access Control) is **not yet supported** for query endpoints — all authenticated users with the
    appropriate role can query all data in the tenant. If you rely on ABAC to restrict access to specific
    shells or submodels, be aware that the query endpoints currently bypass those restrictions. ABAC
    support for query endpoints will be added in a future release.

#### Query Parameters

| Parameter | Type   | Required | Description                                |
|-----------|--------|----------|--------------------------------------------|
| `limit`   | int    | No       | Maximum number of results per page         |
| `cursor`  | string | No       | Pagination cursor from a previous response |

### Request Body

The request body is a JSON object with the following structure:

```json
{
  "$condition": <expression>,
  "$select": "id"
}
```

| Property     | Type       | Required | Description                                        |
|--------------|------------|----------|----------------------------------------------------|
| `$condition` | expression | Yes      | The filter expression (see operators below)        |
| `$select`    | string     | No       | Set to `"id"` to return only identifiers           |

When `$select` is omitted, the full shell or submodel payload is returned.

### Response

```json
{
  "result": [ ... ],
  "paging_metadata": {
    "cursor": "<next-cursor-or-null>",
    "resultType": "Submodel"
  }
}
```

The `resultType` is one of `"Submodel"`, `"AssetAdministrationShell"`, or `"Identifier"`
(when using `$select: "id"`). If `cursor` is `null`, there are no more results.

### Field References

Field references identify the attribute to query. The format is:

```text
$<root>#<attribute>
```

Where `<root>` is `$sm` (submodel), `$sme` (submodel element), or `$aas` (shell).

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

Submodel element fields can include an **idShort path** to target a specific element
in the submodel tree:

```text
$sme.Collection.Property#value
```

This targets the element at path `Collection.Property` within the submodel.

#### Shell Fields (`$aas`)

<!-- markdownlint-disable line-length -->

| Field reference                                                   | Description                        |
|-------------------------------------------------------------------|------------------------------------|
| `$aas#id`                                                         | Shell identifier                   |
| `$aas#idShort`                                                    | Shell short identifier             |
| `$aas#assetInformation.assetKind`                                 | Asset kind (`Instance` or `Type`)  |
| `$aas#assetInformation.assetType`                                 | Asset type                         |
| `$aas#assetInformation.globalAssetId`                             | Global asset identifier            |
| `$aas#assetInformation.specificAssetIds[].name`                   | Specific asset ID name             |
| `$aas#assetInformation.specificAssetIds[].value`                  | Specific asset ID value            |
| `$aas#assetInformation.specificAssetIds[].externalSubjectId.type` | External subject ID reference type |
| `$aas#assetInformation.specificAssetIds[N].name`                  | Name of the Nth specific asset ID  |
| `$aas#assetInformation.specificAssetIds[N].value`                 | Value of the Nth specific asset ID |
| `$aas#submodels[].type`                                           | Type of submodel reference         |
| `$aas#submodels[].keys[].type`                                    | Type of reference keys             |
| `$aas#submodels[].keys[].value`                                   | Value of reference keys            |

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

### Operators

#### Comparison Operators

Comparison operators take exactly two operands (left and right):

```json
{ "$eq": [<left>, <right>] }
```

| Operator       | Description              | Notes                                |
|----------------|--------------------------|--------------------------------------|
| `$eq`          | Equals                   |                                      |
| `$ne`          | Not equals               |                                      |
| `$gt`          | Greater than             | Not allowed on booleans              |
| `$lt`          | Less than                | Not allowed on booleans              |
| `$ge`          | Greater than or equal    | Not allowed on booleans              |
| `$le`          | Less than or equal       | Not allowed on booleans              |
| `$contains`    | String contains          | Case-sensitive                       |
| `$starts-with` | String starts with       | Case-sensitive                       |
| `$ends-with`   | String ends with         | Case-sensitive                       |
| `$regex`       | Regular expression match | POSIX regex, validated at parse time |

#### Logical Operators

```json
{ "$and": [<expr1>, <expr2>, ...] }

{ "$or": [<expr1>, <expr2>, ...] }

{ "$not": <expr> }
```

`$and` and `$or` require at least two elements. `$not` takes a single expression.

#### Match Operator

`$match` scopes multiple conditions to the **same array element**. This is essential when querying
array-valued attributes like submodel elements or specific asset IDs, where you need conditions
to apply to the same entry rather than across different entries.

```json
{ "$match": [<comparison1>, <comparison2>, ...] }
```

Rules:

- Requires at least one comparison
- Cannot contain logical operators (`$and`, `$or`, `$not`) directly
- All conditions inside a `$match` must reference the same array root

### Operands

#### Literals

| Syntax                                      | Type     | Example                      |
|---------------------------------------------|----------|------------------------------|
| `{"$strVal": "text"}`                       | String   | `{"$strVal": "urn:example"}` |
| `{"$numVal": 42.5}`                         | Numeric  | `{"$numVal": 100}`           |
| `{"$boolean": true}`                        | Boolean  | `{"$boolean": false}`        |
| `{"$dateTimeVal": "2024-01-15T00:00:00Z"}`  | DateTime | ISO 8601 format              |
| `{"$timeVal": "14:30:00"}`                  | Time     | `{"$timeVal": "08:00:00"}`   |
| `{"$hexVal": "16#FF0A"}`                    | Hex      | Must start with `16#`        |

#### Type Cast Operators

Cast operators convert a field value to a different type. If the conversion fails, the comparison
evaluates to "invalid" (no match) rather than producing an error.

| Syntax                         | Description      |
|--------------------------------|------------------|
| `{"$strCast": <operand>}`      | Cast to string   |
| `{"$numCast": <operand>}`      | Cast to number   |
| `{"$boolCast": <operand>}`     | Cast to boolean  |
| `{"$dateTimeCast": <operand>}` | Cast to DateTime |
| `{"$timeCast": <operand>}`     | Cast to time     |
| `{"$hexCast": <operand>}`      | Cast to hex      |

#### DateTime Extraction Operators

Extract a component from a DateTime value for numeric comparison:

| Syntax                       | Description          | Range             |
|------------------------------|----------------------|-------------------|
| `{"$year": <operand>}`       | Extract year         |                   |
| `{"$month": <operand>}`      | Extract month        | 1-12              |
| `{"$dayOfMonth": <operand>}` | Extract day of month | 1-31              |
| `{"$dayOfWeek": <operand>}`  | Extract day of week  | 1 (Mon) - 7 (Sun) |

### Examples

#### Find submodels by semantic ID

```json
{
  "$condition": {
    "$eq": [
      {"$field": "$sm#semanticId"},
      {"$strVal": "https://admin-shell.io/zvei/nameplate/2/0/Nameplate"}
    ]
  }
}
```

#### Find submodels by idShort substring

```json
{
  "$condition": {
    "$contains": [
      {"$field": "$sm#idShort"},
      {"$strVal": "Nameplate"}
    ]
  }
}
```

#### Combine conditions with AND

```json
{
  "$condition": {
    "$and": [
      {
        "$eq": [
          {"$field": "$sm#semanticId"},
          {"$strVal": "https://admin-shell.io/zvei/nameplate/2/0/Nameplate"}
        ]
      },
      {
        "$contains": [
          {"$field": "$sm#idShort"},
          {"$strVal": "Nameplate"}
        ]
      }
    ]
  }
}
```

#### Find submodel elements with a specific value (using $match)

Use `$match` to ensure that the semantic ID and value conditions apply to the **same**
submodel element:

```json
{
  "$condition": {
    "$match": [
      {
        "$eq": [
          {"$field": "$sme#semanticId"},
          {"$strVal": "0173-1#02-AAO677#002"}
        ]
      },
      {
        "$eq": [
          {"$field": "$sme#value"},
          {"$strVal": "Musterfirma GmbH"}
        ]
      }
    ]
  }
}
```

#### Query shells by asset kind

```json
{
  "$condition": {
    "$eq": [
      {"$field": "$aas#assetInformation.assetKind"},
      {"$strVal": "Instance"}
    ]
  }
}
```

#### Cross-entity query (shell + submodel attributes)

Find submodels that belong to shells of a specific asset kind:

```json
{
  "$condition": {
    "$and": [
      {
        "$eq": [
          {"$field": "$aas#assetInformation.assetKind"},
          {"$strVal": "Instance"}
        ]
      },
      {
        "$eq": [
          {"$field": "$sm#semanticId"},
          {"$strVal": "https://admin-shell.io/zvei/nameplate/2/0/Nameplate"}
        ]
      }
    ]
  }
}
```

#### Return only identifiers

Add `$select: "id"` to receive only IDs instead of full payloads:

```json
{
  "$condition": {
    "$eq": [
      {"$field": "$sm#semanticId"},
      {"$strVal": "https://admin-shell.io/zvei/nameplate/2/0/Nameplate"}
    ]
  },
  "$select": "id"
}
```

### Error Handling

If the query is syntactically or semantically invalid, the endpoint returns HTTP 400 with an error
message describing what is wrong.

---

## Pagination

Some data can be retrieved page by page. For this, you can pass a limit and a cursor.

The limit determines the maximum size of a page, and the cursor specifies the position from which data retrieval starts.
The result object of such a request contains the cursor value for the next request/page under paging_metadata.cursor.

Interface example:

```csharp
public async Task<IActionResult> GetAllAssetAdministrationShells(
        [FromQuery] List<string>? assetIds = null,
        [FromQuery] string? idShort = null,
        [FromQuery] int? limit = null,
        [FromQuery] string? cursor = null,
        [FromQuery] Core.AssetKind? assetKind = null)
```

Result Model:

```json
{
    "result": {},
    "paging_metadata": {
        "cursor": ""
    }
}
```
