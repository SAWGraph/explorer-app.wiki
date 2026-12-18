# Town dropdown

Narrows a block to specific towns inside the picked counties. Multi select. Leaving it
empty means the whole of the picked counties.

## What it does

It lives in the Region selector, under County, and only renders once at least one county is
picked. It lists the towns of every picked county, grouped under each county's name.

"Town" is the app's word for a **county subdivision**: a town, township, city, plantation,
or census county division where a state has none of those. The options keep the graph's
kind word, so a pick reads `Bar Harbor town`, `Evanston city` or `Niles township`.

A town pick is offered only where it is exact: for a type whose entities link to the town
they sit in (a subdivision link, see `GLOSSARY.md`).

| Type | Town pick | Why |
| --- | --- | --- |
| Wells, facilities, ground water aquifers | Every state | 96.7% to 100% linked |
| Sample results | Illinois, Indiana, Kansas, Maine, Massachusetts, Vermont | 90% or more linked there; Arizona 13.9%, Ohio 0% |
| Surface water, streams | Never | No town links at all |

Elsewhere the dropdown shows but is disabled, with a line under it saying why. Switching a
block to such a type clears its towns. Removing a county drops its towns.

Picked towns replace the counties as the block's region: results, the other dropdowns'
option lists and counts, and the question sentence all narrow to them, and the map draws the
towns' borders over the county outlines.

There is **no fallback list**, for the County dropdown's reason: a wrong list offers filters
that silently match nothing.

## The SPARQL query

Endpoint is `spatialkg`.

```sparql
SELECT ?town ?townName ?county WHERE {
  VALUES ?county { kwgr:administrativeRegion.USA.23009 }
  ?town kwg-ont:administrativePartOf ?county ;
        rdf:type kwg-ont:AdministrativeRegion_3 ;
        rdfs:label ?townName .
} ORDER BY ?townName
```

* `VALUES ?county` holds every picked county.
* `kwg-ont:AdministrativeRegion_3` is the county subdivision level (state is 1, county 2).
* Towns exist only as Data Commons IRIs (`https://datacommons.org/browser/geoId/2300902865`
  is Bar Harbor). The 10 digit code after `geoId/` is what the app stores, and it starts with
  the county's FIPS code (Maine 23, Hancock 009).
* `rdfs:label` is `Bar Harbor town, Hancock County, Maine`. The dropdown keeps the part before
  the first comma, since the county is already the group heading.

Measured live on 2026-12-16: Hancock's 41 towns in 0.10s, the 127 of Cook, Cumberland and
Penobscot together in 0.12s.

## How a town filters a result

For a town-linked type the query checks the cell and the entity's own link:

```sparql
?s2target spatial:connectedTo <https://datacommons.org/browser/geoId/2300902865> .
?wellC    spatial:connectedTo <https://datacommons.org/browser/geoId/2300902865> .
```

The town side is written as its own sub-SELECT. Inline, a town of samples made "samples in
Bar Harbor downstream of facilities" take about 35s; fenced, about 3s, same rows. See
`docs/QUERY-SWEEP.md`, Part 13.

## How it is wired up

* `useTowns(countyCodes)` in `ui/hooks/useDiscoveryQueries.ts`, cached under
  `['towns', <sorted county codes>]` with `staleTime: Infinity`, enabled once a county is
  picked.
* The query text is built by `buildDiscoverTownsQuery()` in `engine/templates/regions.ts`.
* The rule for which blocks take towns is `townPickBlocker()` in `engine/towns.ts`, read from
  each entity module's `townLinks`.
* Stored on the block as `region.townCodes` and `region.townLabels`.

## If it looks wrong

**No Town dropdown.** No county is picked.

**Disabled.** The block's type has no town links, or it is sample results in a state where
most have none. The line under the dropdown says which.

**A town returns fewer entities than its cells hold.** Expected: an entity in a cell that
crosses the town line counts only for the town it links to.

## See also

* [County](Dropdowns%20County)
* [Dropdowns](Dropdowns), the index of all filter controls
