## File List

The files under `./dist/json/*` are generated:
- `defaults.json` - A JSON object containing _only_ the default strings
- `resources.json` - A JSON object containing _only_ the community resources
- `featureCollection.json` - A GeoJSON FeatureCollection containing _only_ the custom Features
- `completeFeatureCollection.json` - A GeoJSON FeatureCollection of _all_ Features, each with available resources included in a `resources` property, and all text strings and urls resolved.
- `img/*` - SVG logos for all the resource types

> <br></br>
> 🧐: "Why use `.json` instead of `.geojson` as the file extension for generated GeoJSON files?"<br/></br>
> 🤓: "So you can `require` or `import` them as modules into other JavaScript code if you want."<br/></br>
> <br></br>


Each file is available in both regular `.json` or minified `.min.json` format.


## Metadata

Each JSON file contains a block of metadata like:
```js

"_meta": {
    "version": "5.10.0",
    "generated": "2025-10-21T22:25:05.696Z",
    "url": "https://raw.githubusercontent.com/osmlab/osm-community-index/main/dist/json/resources.json",
    "hash": "38571da825ce9e57b9310167375442d8"
}
```

- `version` - the semantic version of project when the file was generated
- `generated` - the date that the file was generated
- `url` - source url where the file is available
- `hash` - MD5 hash of the file
