# Kraken Built-in Views

![backend](https://img.shields.io/badge/backend-1f6feb)
![kraken](https://img.shields.io/badge/kraken-7c3aed)
![couchdb](https://img.shields.io/badge/couchdb-555555)
![javascript](https://img.shields.io/badge/javascript-555555)

The CouchDB views that the Kraken, the backend of the [Cardinal SDK](https://github.com/icure/cardinal-sdk), can use to search its data. A view is a small JavaScript function that builds an index, for example "contacts by opening date".

> [!WARNING]
> Kraken Lite can download the `main` branch of this repository when it starts. Test your changes before you merge them, and do not rename or remove a view that is in use.

## How it is used

By default, Kraken Lite creates its views from its own code. With **custom design documents**, it creates only the views that you choose, and takes them from this repository.

To use this in [Kraken Lite](https://github.com/icure/kraken-lite#custom-design-documents), give it the schema file that you downloaded from the Cockpit:

```bash
-Dicure.customentities.designDocSchemaPath=/path/to/schema.json
```

To use your own copy of the views, make a public fork on GitHub and add its address. Kraken Lite reads its `main` branch:

```bash
-Dicure.customentities.builtinViewsRepository=https://github.com/your-name/kraken-builtin-views
```

## Structure

There is one folder for each type of data, such as `patient`, `contact` or `invoice`.

| Path | What it contains |
|---|---|
| `<entity>/views.json` | The list of views for this entity |
| `<entity>/map/` | The functions that build each index |
| `<entity>/reduce/` | The functions that combine results (only a few entities have one) |
| `lib/` | Code shared by several views |

## Add a view

1. Create the function in the `map` folder of the entity. For example, `agenda/map/By_user.js`:

   ```javascript
   map = function(doc) {
       if (doc.java_type === 'org.taktik.icure.entities.Agenda' && !doc.deleted) {
           emit(doc.userId, null);
       }
   }
   ```

2. Add the view to the `views.json` file of the same entity:

   ```json
   "by_user": {
     "map": "map/By_user.js",
     "reduce": null,
     "weight": 100,
     "affinities": [],
     "libResources": {}
   }
   ```

3. Test it with Kraken Lite, using your fork.

| Field | Description |
|---|---|
| `map` | The path of the map function |
| `reduce` | `null`, a CouchDB function such as `_count`, or the path of a file in `reduce/` |
| `weight` | TODO |
| `affinities` | TODO |
| `libResources` | The files from `lib/` that the view needs |

To use shared code, add the file to `libResources`, for example `"normalize": "normalize.js"`. Then load it in the function with `require('views/lib/normalize')`.

## Change an existing view

Kraken Lite does not update a view that it has already created. After you change a view here, existing installations keep the old version.

## Help

- [Cardinal documentation](https://docs.icure.com/)
- [Discord community](https://discord.gg/eJzV864ahA)
- Bugs: [open an issue](https://github.com/icure/kraken-builtin-views/issues)
- Other questions: [contact@icure.com](mailto:contact@icure.com)
