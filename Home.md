Welcome to the landschappen wiki!

Linkjes:

## Plantplaatjes, ideetjes:

- https://www.dbnl.org/zoek/solr/titelZoek.php?zoek=flora&prefilter=titels

  - Gifjes (pentekeningne) uit Eli Heimans, Hein Willems Heinsius, Jac. P. Thijsse: https://www.dbnl.org/titels/titel.php?id=heim004geil01

  - Heule mooie platen als pdf: https://www.dbnl.org/titels/titel.php?id=oude015natu02

- [1265 Botanie plaatjes UvA Bijzondere Collecties](https://www.uvaerfgoed.nl/beeldbank/nl/xsearch?metadata=botanie), zijn ook te vinden in een [triply sparql endpoint](https://lod.uba.uva.nl/UB-UVA)

- De [Wellcome Collection](https://wellcomecollection.org/images?query=plant) heeft ook [allerlei apis](https://developers.wellcomecollection.org/) (En IIIF!)

- Alle 250 afbeeldingen uit Nozeman en Sepp zijn opgenomen in [Wikimedia Commons!](https://commons.wikimedia.org/wiki/Category:Nederlandsche_vogelen_van_Nozeman_en_Sepp) Hoeven we ze niet meer uit te knippen ;-)
Menno wat zei jij nou over de koppeling van Commons en wikidata? Hoe komt dat tot stand?

## Beestjes

In [de commons category Iconographia_Zoologica](https://commons.wikimedia.org/wiki/Category:Iconographia_Zoologica) 7000 afbeeldingen van van alles, met wetenschappelijke namen (maar veelal nog niet als structured data).

## Databronnen

- [Naturalis bronnen](https://docs.biodiversitydata.nl/en/latest/)
- [Naturalis collecties](https://www.naturalis.nl/collecties-van-naturalis)
- [KB Vogelen, index met naam+latijnse naam](https://www.kb.nl/themas/boekkunst-en-geillustreerde-boeken/nederlandsche-vogelen-van-nozeman-en-sepp/nederlandsche-vogelen-index)

De Naturalis api kan ook bevraagd worden naar alle specimen die in een specifiek gebied zijn gevonden. Het gebied kan een polygoon zijn, maar ook een id van een gebied uit de gebieden api. Bijvoorbeeld:

https://api.biodiversitydata.nl/v2/specimen/query/?_querySpec=%7B%0A%20%20%22conditions%22%3A%20%5B%0A%20%20%20%20%7B%0A%20%20%20%20%20%20%22field%22%3A%20%22gatheringEvent.siteCoordinates.geoShape%22%2C%0A%20%20%20%20%20%20%22operator%22%3A%20%22IN%22%2C%0A%20%20%20%20%20%20%22value%22%3A%20%221002522%40GEO%22%0A%20%20%20%20%7D%0A%20%20%5D%0A%7D

Het onleesbare urlencoded stukje leesbaar:

```
{
  "conditions": [
    {
      "field": "gatheringEvent.siteCoordinates.geoShape",
      "operator": "IN",
      "value": "1002522@GEO"
    }
  ]
}
```
Zie verdere api info [hier](https://docs.biodiversitydata.nl/en/latest/doc-spec-services/geo/#available-services)

