*Read this page in [English](External-Access)*

# 外部アクセスについて
Tailormade では、以下のケースに限定して外部との通信を行います。

## Mojang API
型紙の「オリジナルデザイナー」情報を取得するために、Mojang のパブリック API にアクセスします（URL : `https://sessionserver.mojang.com`）。

このとき、リクエストにはオリジナルデザイナーの UUID が含まれ、レスポンスにはその UUID から取得できたユーザーデータ（名前）が含まれます。

やり取りされる情報はすべて一般に公開されているもののみであり、パスワード等の秘匿されるべき情報はリクエストにもレスポンスにも一切含まれていません。