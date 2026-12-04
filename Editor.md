*Read this page in [日本語](Editor-JA)*

# Design Table
The Design Table is a block used to edit and save clothing designs.

## How to Use the Editor
1. Interact with the Design Table.
2. Place a Pattern item into the pattern slot at the top-left.
3. (For new patterns) Select the type of pattern you want to edit.
4. Start designing!
5. Click the Save button at the bottom-right to complete your design.

## Editor Controls

### Drawing Tools
| Action | Key / Mouse Input | Description |
|:---:|---|---|
| Brush Mode | Click the Brush icon<br>`B` / `P` key | The most basic tool for drawing your design. |
| Eraser Mode | Click the Eraser icon<br>`E` key | Erases drawn pixels, making them transparent. |
| Bucket Fill Mode | Click the Bucket icon<br>`G` key | Fills a contiguous area of the same color starting from the clicked pixel. |
| Eyedropper Mode | Click the Eyedropper icon<br>`I` key | Picks the color of the clicked pixel. |
| Selection Mode | Click the Selection icon<br>`M` key | Click, drag, and release to select an area and move it around. |
| Color Selection | Click the Color Palette | Click any point on the color palette to draw with that color. |
| Color Input | Enter values in R/G/B fields | Enter the specific RGB values for the color you want to use. |
| Undo | `Ctrl` + `Z` | Reverts the last action by one step. |
| Redo | `Ctrl` + `Shift` + `Z` | Redoes the previously undone action by one step. |
| Draw Straight Line | `Shift` + Click | First click a starting point, then hold `Shift` and move the mouse to preview a straight line from the start point to the cursor. Click again to draw the line. |

### Pattern Settings & Loading
| Action | Key / Mouse Input | Description |
|:---:|---|---|
| Load Template | Click the `TEMPLATES` button at the bottom | Appears after inserting a pattern and selecting its type. |
| Body Type Selection | Click `REG` / `SLIM` under TYPE at the bottom | Appears after inserting a pattern and selecting its type.<br>Sets whether the current pattern is for the classic body type (Steve) or the slim body type (Alex).<br>*Note: This setting only affects Top patterns.* |

### Layer Operations
| Action | Key / Mouse Input | Description |
|:---:|---|---|
| Select Layer | Click a layer | Selects the layer you want to edit. |
| Add Layer | Click the Add Layer button | Adds a new layer. The button disappears once the maximum layer limit is reached. |
| Delete Layer | `Delete` key | Select a layer and press `Delete` to remove it. |
| Toggle Layer Visibility | Click the Eye icon on a layer<br>`Backspace` key | Toggles the visibility of the selected layer. Layers saved while hidden will not appear when the clothing is tailored. |
| Adjust Layer Opacity | `←` key (Increase transparency)<br>`→` key (Decrease transparency) | Adjusts the opacity of the selected layer in 5% increments. |

## Other Interface Elements

### Preview Slots
At the bottom-left of the preview screen, there are 3 pattern slots. Any patterns placed in these preview slots will be reflected on the preview model.

### Settings Buttons
At the bottom-right of the screen, there is a Lock icon button and a "SKIN OV." button.
- **Lock Button**: Sets the lock status of the pattern. When the background is orange, the current pattern will be saved in a locked state.
- **SKIN OV. Button**: Toggles the visibility of the default skin overlay (outer layer). It is hidden by default (orange background); if you intentionally want to display it, click the button to enable it (light blue background).