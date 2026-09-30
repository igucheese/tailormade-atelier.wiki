*Read this page in [English](Faq)*

# FAQ

<details>
<summary>対応している防具は？</summary>

理論上、すべての防具に対応しています。実際にテスト済みの防具は以下のとおりです。<br>

- バニラ
- The Aether
- The Undergarden
- Epic Knights
- Twilight Forest
- Mowzie's Mobs
- Vinery Mod

</details>

<details>
<summary>防具の性能はどうなる？</summary>

エンチャントを含め、すべて維持されます。変わるのはあくまでも見た目だけです。
</details>

<details>
<summary>トリムはどうなる？</summary>

トリムも含め、見た目は上書きされます。そのため、トリムは表示されません。<br>
*※より正確には、本来の見た目の描画をキャンセルしてオリジナルの見た目を描画するという仕組みであり、本来の見た目を消すわけではありません。そのため、見た目を戻すのも簡単です。*
</details>

<details>
<summary>対応状況は？ 他バージョンやローダーへの対応予定はあるの？</summary>

v1.0.5現在、バージョンは 1.21.1、ローダーは NeoForge と Fabric に対応しています。<br>
具体的なバージョン・ローダー展開は検討中ですが、26.1 などより新しいバージョンへの対応を優先的に検討しています。<br>
なお、有志による過去バージョンへのバックポートも歓迎です！
</details>

<details>
<summary>マルチプレイ時、サーバーにも導入必須？</summary>

**はい。** Tailormade はサーバー側にデータを保存し、クライアント側で描画するしくみであるため、サーバー・クライアント両方に導入が必要です。ご了承ください。
</details>

<details>
<summary>他のコスメティックMODとの互換性は？</summary>

*Cosmetic Armor Reworked* は見た目用の防具を指定できる素晴らしい MOD ですが、実際のところ **Tailormade との相性は抜群です！**<br>
Tailormade で好きな見た目を適用した防具を一度作ってしまえば、 Cosmetic Armor Reworked の追加スロットを活用してずっとお気に入りの服を着ることができます。
</details>

<details>
<summary>シェーダーとの相性は？</summary>

Iris で問題なく描画できることを確認しています。<br>
OptiFine や Oculus に関しては未確認です。ご了承ください。
</details>

<details>
<summary>透明・半透明のデザインは可能？</summary>

**はい。** デザイン時にレイヤー単位で透過度を設定できるほか、何も描画していないピクセルは透明として表現されます。<br>
そのため、破れ加工などの表現も自由自在です！
</details>

<details>
<summary>テクスチャの解像度は？</summary>

バニラ準拠の 64 x 64 サイズとして合成されます。<br>
各パーツの大きさもバニラのスキンと同様です。
</details>

<details>
<summary>モデルタイプが違うことでデザインが崩れる可能性はある？</summary>

**はい。** 上衣のみ、 Alex 型と Steve 型でテクスチャの座標が異なるというマイクラの仕様上、Alex 型用に制作したデザインが Steve 型では変に表示される（逆も同様）場合があります。<br>
そのため、デザイン時に対応するタイプを明示的に選択できるようにしています。
</details>

<details>
<summary>自分が描いたデザインを友達にあげたり、バックアップしたりできますか？</summary>

**はい。** 型紙マネージャーのインポート・エクスポート機能をご活用ください。
</details>

<details>
<summary>インポート・エクスポートのファイル形式は？ また、外部ソフトで描いた画像（pngなど）を読み込める？</summary>

インポート・エクスポートに使用するファイル形式は `.nbt` です。<br>
また、現時点では png などの画像を読み込んで適用する機能はございません。
</details>

<details>
<summary>クラフトレシピはどこで確認できる？</summary>

必要な素材（たとえば型紙の場合は紙）を入手した際に自動でレシピが登録されるほか、JEI 等でもご確認いただけます。
</details>

<details>
<summary>仕立て時の染料コストはどれくらい？</summary>

デザインに使用されている色に応じてコストは変わります。一般的に、白いほど高いです（*白は R=255、G=255、B=255とすべての色要素を沢山使うため*）が、デフォルトでは赤・緑・青染料1つずつで数着の服を仕立てられる程度のコストです。<br>
なお、 config またはコマンドにてコストに掛け合わせる倍率を設定いただけます。
</details>

<details>
<summary>仕立てたあとの防具にエンチャントできる？</summary>

**はい。** 通常の防具と同様にエンチャント可能です。
</details>

<details>
<summary>仕立てたあとの防具を鍛冶台でアップグレードできる？</summary>

**はい。** 通常の防具と同様にダイヤ→ネザライト等にアップグレード可能です。
</details>