# StDBHelper

``StDBHelper`` is a helper class containing various different helper methods for interacting with Pogly. The point of this is to help those who don't know how SpacetimeDB works and internal spaghetti that is Pogly.

Some actions **require moderator permissions** for the bot identity. These are marked accordingly.

### `GetActiveLayout()`
Gets the currently active layout.

```ts
const stdb = new StDBHelper();
const layout = stdb.GetActiveLayout();
```

### `GetLayoutByName(name: string)`
Gets a layout by its name (case-sensitive).

```ts
const stdb = new StDBHelper();
const layout = stdb.GetLayoutByName("Default");
```

### `SetLayoutActiveByName(name: string)`
Sets the specified layout as active.  
⚠️ **Requires bot identity to be a moderator.**

```ts
const stdb = new StDBHelper();
stdb.SetLayoutActiveByName("Default");
```

### `GetElementByID(elementID: number)`
Retrieves an `Elements` row by ID.

```ts
const element = stdb.GetElementByID(1);
```

### `GetElementStructByID(elementID: number)`
Retrieves the `ElementStruct` payload for an element.  
Logs an error if the element cannot be found.

```ts
const struct = stdb.GetElementStructByID(1);
```

### `GetElementDataByID(elementDataID: number)`
Retrieves an `ElementData` row by ID.

```ts
const data = stdb.GetElementDataByID(55);
```

### `DeleteElementByID(elementID: number)`
Deletes an element by its ID.  
Logs an error if the element cannot be found.

```ts
stdb.DeleteElementByID(500);
```

### `UpdateElementStruct(elementID: number, struct: ElementStruct)`
Replaces an element’s struct with a new one.  
Logs an error if the element cannot be found.

```ts
stdb.UpdateElementStruct(123, newStruct);
```

### `SpawnText(text, layout, size?, color?, font?)`
Spawns a text element into the given layout.

- `size` defaults to `72`.  
- `color` defaults to `#FFFFFF`.  
- `font` defaults to `"Roboto"`.

```ts
stdb.SpawnText("Hello World", layout, 48, "#FF00FF", "Inter");
```

### `EditTextByID(elementID, newText)`
Edits the text content of an existing text element.

```ts
stdb.EditTextByID(100, "Updated message");
```

## Images

### `SpawnImage(elementDataID, layout, width?, height?)`
Spawns an image element from an existing `ElementData`.  
Defaults to `dataWidth` and `dataHeight` if not provided.

```ts
stdb.SpawnImage(42, layout);
stdb.SpawnImage(42, layout, 800, 600);
```

### `EditImageByID(elementID, imageData)`
Replaces an existing image element’s data while preserving its size.  
⚠️ **Requires bot identity to be a moderator.**

```ts
stdb.EditImageByID(300, "data:image/png;base64,...");
```

### `SpawnWidget(elementDataID, layout, width?, height?)`
Spawns a widget element from an existing `ElementData`.

```ts
stdb.SpawnWidget(77, layout);
```

### `EditWidgetVariable(elementID, variableName, variableValue)`
Updates a single variable inside a widget’s `rawData`.  
If no `rawData` exists, the base schema from `ElementData` is loaded.  
⚠️ **Requires bot identity to be a moderator.**

```ts
stdb.EditWidgetVariable(999, "title", "Welcome!");
```