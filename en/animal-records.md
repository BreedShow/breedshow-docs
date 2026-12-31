# Breed Show unified animal records: breeding records, breeder websites and marketplace listings

[Documentation](../README.md) · [Русский](../ru/animal-records.md)

A Breed Show animal record is a persistent information record of an individual pedigree cat or dog. It exists as a distinct object in the platform and supplies relevant information to several services. A sales listing is one use of an animal record, not the record itself.

## How information is connected

```mermaid
flowchart TD
    A["Unified animal record"] --- P["Parents and ancestors"]
    A --- L["Litter and offspring"]
    A --- C["Breeder account"]
    A --> M["Marketplace"]
    A --> S["Showroom"]
    A --> W["Website and widgets"]
```

This diagram shows logical relationships and the reuse of information, not internal source code or a public API.

## Animal record versus sales listing

| Animal record | Sales listing |
|---|---|
| Persistent record of an individual animal | Public offer for prospective owners |
| Name, breed, ancestry, breeder and litter relationships, other available records | Information about the current offer, conditions and seller contact |
| Used in breeder management, pedigree data, public pages and website modules | Used in the marketplace and related sections |
| Can remain after a sale listing ends | Can be withdrawn when the offer is no longer current |

## A breeder's workflow

1. Create an animal record or locate its existing record.
2. Enter accurate information from available documents.
3. Connect the animal to its parents and litter within supported functionality.
4. Use the existing record to present breeding animals, litters, website content or current listings as appropriate.
5. Update the record within the available editing permissions and check its presentation in the relevant services.
6. When the animal is no longer being offered to prospective owners, withdraw the offer. The animal record remains useful for breeding history.

A single record can be used across several services. This reduces duplicated data entry and helps preserve relationships across generations.

## What prospective owners can learn

Besides photos and current listing details, prospective owners may explore available information about the individual animal, its ancestry and the breeder. Important information and official documents should be checked directly with the breeder.

## Frequently asked questions

**Is the animal record deleted when an advertisement is withdrawn?** Ending a listing does not by itself delete the record. The official rules specify how linked information is retained.

**Is the record an official pedigree certificate issued by a club?** No. It contains informational ancestry records. Breed Show does not issue official pedigree certificates.

**Do I need separate animal records for different websites?** Where supported, existing records can be reused through platform services instead of creating duplicates.

## Sources and examples

- [Animal Card Rules](https://breed.show/legal/animal-card-rules), sections 2, 4, 7 and 10.
- [Electronic pedigree database](pedigree-database.md).
- [Website widgets](breeder-widgets.md).
- [Cutie Coil cattery](https://breed.show/cutiecoil).
- [Dionis kennel](https://breed.show/dionis).

This description reflects the published rules and purpose of the service as of 31 December 2026. Individual actions depend on account permissions and the current interface.
