---
title: Microsoft Container Registry のイメージを StableBuild でキャッシュする
date: 2026-12-11
category: 記事
description: StableBuild の Docker ミラーが Microsoft Container Registry に対応しました。.NET SDK や Azure の開発ツールなどの公開イメージをキャッシュしておけば、配布元でタグが差し替えられたり削除されたりしても、同じイメージを使い続けられます。
hero: https://cdn.prod.website-files.com/6558cb02ceb72f12e74052f7/6b1b352c5cd744c0f817ad9b_microsoft_icecube.png
en_url: https://www.stablebuild.com/blog/cache-microsoft-container-registry-images-with-stablebuild
---

StableBuild の [Docker ミラー](https://stablebuild.gitbook.io/stablebuild-docs/docs/ja/mirrors-and-caches/docker-mirror)が Microsoft Container Registry（MCR、`mcr.microsoft.com`）に対応しました。.NET SDK や Azure の開発ツール、Dev Containers などの公開イメージも、ビルドに使うほかの依存関係と一緒に保存できます。

## イメージを保存する理由

.NET アプリケーションをコンテナで動かす場合、ビルドには SDK イメージを、実行にはランタイムイメージを使うのが一般的です。これらのイメージは、アプリケーションのコードとは関係なく更新されます。Microsoft の[イメージ更新ポリシー](https://github.com/dotnet/dotnet-docker#image-update-policy)では、ベースイメージが更新されたときや .NET の新バージョンがリリースされたときに加えて、セキュリティ修正を取り込むために毎月、イメージを再ビルドすることになっています。

そのため、同じ Dockerfile で同じタグを指定していても、ビルドキャッシュなしでビルドし直すと、イメージに含まれるソフトウェアのバージョンが前回と異なることがあります。

タグの代わりにダイジェストを指定すれば、使うイメージを固定できます。ただし、そのイメージがいつまでも MCR から取得できるとは限りません。StableBuild なら、イメージそのものも保存しておけます。

## 使い方

MCR のイメージをキャッシュするには、イメージ名の先頭に StableBuild の Docker ミラーのホスト名を付けます。たとえば、.NET 10 SDK を使う場合は次のようになります。

```dockerfile
FROM <your-api-key>.dockermirror.stablebuild.com/mcr.microsoft.com/dotnet/sdk:10.0
```

イメージを初めてミラー経由でプルすると、StableBuild が MCR から取得してキャッシュします。以降は、MCR 側でタグが差し替えられたり削除されたりしても、同じイメージ名とタグでキャッシュから取得できます。

ホスト名には API キーが含まれるため、Dockerfile を公開するなどキーが外から見える場合は、通常の API キーではなく[公開 API キー](/blog/public-api-keys-for-reproducible-open-source-builds)を使ってください。

## イメージの計画的な更新

コンテナイメージを保存しておけば、以前のリリースを再ビルドするときも、新たに開発環境を構築するときも、同じイメージを使えます。セキュリティアップデートを含む新しいイメージへの切り替えは、普段のメンテナンスの中で時期を決めて行えます。

MCR のミラーは、無料の Community プランでも使えます。[アカウントを作成](/pricing)して、ぜひ次のビルドで試してみてください。
