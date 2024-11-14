Translations are managed using the [Transifex](https://explore.transifex.com/openstreetmap/id-editor/) platform.
After signing up, you can go to [iD's project page](https://app.transifex.com/openstreetmap/id-editor/dashboard/),
select a language and click **Translate** to start translating.

The translation strings for this project are located in a resource called
[**community**](https://app.transifex.com/openstreetmap/id-editor/community/).

&nbsp;

#### What to translate

All community resources automatically support localization of the `name`, `description`, and `extendedDescription` text.
These fields should be written in US English.

```js
"strings": {
  "name": "Bay Area OpenStreetMappers",
  "description": "Improve OpenStreetMap in the Bay Area",
  "extendedDescription": "This group is about growing the OpenStreetMap community here in the Bay Area. Our events are open to everyone, from open source enthusiasts, cyclists, GIS professionals, geocachers, and beyond. Anyone and everyone who is interested in maps, map making and free map data is welcome to join our group as well as attend our events."
}
```

If a resource includes events, you can choose whether to write the
`name`, `description`, and `where` fields in your local language, or
write in US English and add `"i18n": true` to allow translation of these
values (useful for events with a wider audience).

```js
{
  "id": "OSM-US-Slack",
  "name": "OpenStreetMap US Slack",
  …
  "events": [
    {
      "id": "mappingusa2021",
      "i18n": true,
      "name": "Mapping USA 2021",
      "description": "This virtual event is a celebration of all things OpenStreetMap and our community. This year, we will take a virtual road trip through OpenStreetMap across the United States.",
      "where": "online",
      "when": "2021-may-20",
      "url": "https://wiki.openstreetmap.org/wiki/United_States/Events/MappingUSA"
    }
}
```

