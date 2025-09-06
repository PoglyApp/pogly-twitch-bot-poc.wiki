# `CoordinatesHelper`

The `CoordinatesHelper` class provides utility methods to calculate `{ X, Y }` coordinates for the stream preview window in the editor.
It uses `StDBHelper` to fetch element dimensions and aligns them at specific screen positions.

- Corners (top-left, bottom-right, etc.)  
- Centered edges (top middle, left middle, etc.)  
- Exact screen center  

## Corner Positions

### `TopLeft()`
Returns the coordinates for the **top-left corner** of the screen.

```ts
const coords = helper.TopLeft();
// { X: 0, Y: 0 }
```

### `TopRight(elementID: number)`
Returns the coordinates for the **top-right corner** of the screen, accounting for element width.

```ts
const coords = helper.TopRight(123);
// { X: 1920 - width, Y: 0 }
```

### `BottomLeft(elementID: number)`
Returns the coordinates for the **bottom-left corner**, accounting for element height.

```ts
const coords = helper.BottomLeft(123);
// { X: 0, Y: 1080 - height }
```

### `BottomRight(elementID: number)`
Returns the coordinates for the **bottom-right corner**, accounting for element width and height.

```ts
const coords = helper.BottomRight(123);
// { X: 1920 - width, Y: 1080 - height }
```

## Edge-Centered Positions

### `TopMiddle(elementID: number)`
Centers the element horizontally at the **top edge**.

```ts
const coords = helper.TopMiddle(123);
// { X: (1920 - width)/2, Y: 0 }
```

### `BottomMiddle(elementID: number)`
Centers the element horizontally at the **bottom edge**.

```ts
const coords = helper.BottomMiddle(123);
// { X: (1920 - width)/2, Y: 1080 - height }
```

### `LeftMiddle(elementID: number)`
Centers the element vertically at the **left edge**.

```ts
const coords = helper.LeftMiddle(123);
// { X: 0, Y: (1080 - height)/2 }
```

### `RightMiddle(elementID: number)`
Centers the element vertically at the **right edge**.

```ts
const coords = helper.RightMiddle(123);
// { X: 1920 - width, Y: (1080 - height)/2 }
```

## Center Position

### `Center(elementID: number)`
Places the element in the **center of the screen**, accounting for both width and height.

```ts
const coords = helper.Center(123);
// { X: (1920 - width)/2, Y: (1080 - height)/2 }
```
