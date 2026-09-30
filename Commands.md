*Read this page in [日本語](Commands-JA)*

# Commands
> **Note:** All of the following commands require administrator permissions (OP).

| Command | Action | Description |
|---|---|---|
|`/tailormade set dyeCost <multiplier>`| Setting tailoring cost | Sets the multiplier for the amount of dye required for tailoring. Please set a float value (The default value is `1.0`). |
| `/tailormade getAllPatterns` | Get Pattern List | Retrieves all currently registered designs and displays their names, IDs, and designer IDs in the chat message. |
| `/tailormade create template <inputFileName> <outputFileName>` | Create Template File | Reads the `.nbt` file specified in `inputFileName`, converts it to `.json`, and saves it under the name specified in `outputFileName`. <br><br>*Note: The target `.nbt` file must be placed in the `tailormade_exports` folder (typically under `.minecraft` for singleplayer, or in the server root folder for multiplayer). The generated `.json` file will be output to the `tailormade_templates` folder.* |
| `/tailormade oldData count` | Count Legacy Data | Counts the number of data entries from `v1.0.0` that require conversion. |
| `/tailormade oldData merge` | Port Legacy Data | Converts legacy data from `v1.0.0` into the current data storage format. |
| `/tailormade oldData cleanUp` | Clean Up Legacy Data | Deletes legacy data from `v1.0.0`. This command will not execute if `merge` has not been performed beforehand. |