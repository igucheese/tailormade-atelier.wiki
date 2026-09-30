*Read this page in [日本語](Faq-JA)*

# FAQ

<details>
<summary>Which armor pieces are supported?</summary>

In theory, all armor is supported. The following armor mods/vanilla armors have been verified to work:<br>

- Vanilla
- The Aether
- The Undergarden
- Epic Knights
- Twilight Forest
- Mowzie's Mobs
- Vinery Mod

</details>

<details>
<summary>What happens to armor stats and attributes?</summary>

Everything, including enchantments, will be fully preserved. Only the visual appearance changes.
</details>

<details>
<summary>What happens to Armor Trims?</summary>

The armor's visual model, including Armor Trims, will be overwritten. As a result, trims will not be displayed.<br>
*※ To be more precise, the mod cancels the rendering of the original appearance and draws your custom design instead. It does not delete the original data, so reverting back to the original look is easy.*
</details>

<details>
<summary>What is the current version support? Are there plans for other versions or mod loaders?</summary>

As of v1.0.5, Minecraft 1.21.1 is supported on both NeoForge and Fabric.<br>
While plans for other versions and loaders are still being considered, we are prioritizing newer versions such as 26.1.<br>
Community backports to older versions by volunteers are always welcome!
</details>

<details>
<summary>Is this mod required on the server for multiplayer?</summary>

**Yes.** Tailormade stores data on the server side and renders it on the client side, so the mod must be installed on both the server and client.
</details>

<details>
<summary>Is it compatible with other cosmetic armor mods?</summary>

*Cosmetic Armor Reworked* is a great mod for equipping cosmetic armor, and in fact, **it works fantastically with Tailormade!**<br>
Once you tailor an armor piece with your preferred look using Tailormade, you can place it in Cosmetic Armor Reworked's cosmetic slots to wear your favorite outfit continuously.
</details>

<details>
<summary>Is it compatible with shaders?</summary>

We have confirmed that it renders properly using Iris.<br>
Compatibility with OptiFine or Oculus has not been confirmed yet.
</details>

<details>
<summary>Can I create transparent or semi-transparent designs?</summary>

**Yes.** You can adjust transparency per layer during design, and pixels left unpainted will be treated as transparent.<br>
This allows you to easily create effects like ripped or torn clothing!
</details>

<details>
<summary>What is the texture resolution?</summary>

Textures are composite images matching the vanilla 64 x 64 size.<br>
The dimensions for each part are identical to vanilla player skins.
</details>

<details>
<summary>Could designs break due to different model types (Alex vs. Steve)?</summary>

**Yes.** Due to Minecraft's specifications where chest texture coordinates differ between Alex and Steve models, a design made for Alex may look distorted on a Steve model (and vice versa).<br>
To address this, you can explicitly select the target model type when designing.
</details>

<details>
<summary>Can I share my custom designs with friends or back them up?</summary>

**Yes.** Please use the import and export features available in the Pattern Manager.
</details>

<details>
<summary>What file format is used for import/export? Can I import external images (e.g., PNG)?</summary>

The file format used for importing and exporting is `.nbt`.<br>
Currently, there is no feature to directly import and apply standard image formats like `.png`.
</details>

<details>
<summary>Where can I check crafting recipes?</summary>

Recipes are automatically unlocked in your recipe book when you obtain the required materials (e.g., paper for patterns). You can also view them using recipe viewing mods like JEI.
</details>

<details>
<summary>How much dye does tailoring cost?</summary>

The cost varies depending on the colors used in your design. Generally, brighter/whiter colors cost more (*since white requires maximum RGB values: R=255, G=255, B=255*). By default, using one of each Red, Green, and Blue dye provides enough color capacity to tailor a few outfits.<br>
You can adjust the dye cost multiplier in the config file or via commands.
</details>

<details>
<summary>Can I enchant an armor piece after it has been tailored?</summary>

**Yes.** It can be enchanted just like any normal armor piece.
</details>

<details>
<summary>Can I upgrade a tailored armor piece at a Smithing Table?</summary>

**Yes.** It can be upgraded (e.g., from Diamond to Netherite) at a Smithing Table just like standard armor.
</details>