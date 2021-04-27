All community resources automatically support localization of the
`name`, `description`, and `extendedDescription` text.  These fields
should be written in US English.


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

Translations are managed using the [Transifex](https://www.transifex.com/projects/p/id-editor/) platform.
After signing up, you can go to [iD's project page](https://www.transifex.com/projects/p/id-editor/),
select a language and click **Translate** to start translating.

The translation strings for this project are located in a resource called
[**community**](https://www.transifex.com/openstreetmap/id-editor/community/).
