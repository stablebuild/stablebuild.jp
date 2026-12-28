---
title: docker image prune を実行しても、ビルドキャッシュが残る理由
date: 2026-12-28
category: 記事
description: docker image prune -a を実行しても、次のビルドで CACHED と表示されることがあります。BuildKit のビルドキャッシュを確認・削除する方法と、既存のキャッシュを残したまま空のキャッシュでビルドを試す方法を紹介します。
hero: https://cdn.prod.website-files.com/6558cb02ceb72f12e74052f7/6b3204af2e9ef0c14930989d_broom_cache.png
en_url: https://www.stablebuild.com/blog/why-docker-still-uses-cached-data-after-docker-image-prune
---

Docker を長く使っていると、ビルドのあとに `docker image prune` で後片付けをするのが習慣になっているかもしれません。

`-a` を付けて未使用のイメージをすべて削除したのに、次のビルドでまた `CACHED` と表示された、という経験はないでしょうか。

これは、現在の Docker がビルドキャッシュをイメージとは別に管理しているためです。

## BuildKit で何が変わったのか

Docker の従来のビルダーは、ビルドの中間結果をイメージとして保存していました。2023年2月にリリースされた [Docker Engine 23.0](https://docs.docker.com/engine/release-notes/23.0/) からは、Linux で BuildKit が標準のビルダーになっています。

BuildKit は、中間結果を独自のキャッシュに保存します。`docker image prune` は dangling イメージ（タグがなく、どのコンテナからも使われていないイメージ）を、`docker image prune -a` はコンテナで使われていないすべてのイメージを削除しますが、どちらも BuildKit のキャッシュは削除しません。

ビルドキャッシュの中身は、BuildKit 用の Docker CLI プラグインである [Buildx](https://docs.docker.com/reference/cli/docker/buildx/) で確認できます。

```bash
docker buildx du
```

キャッシュを削除するには、次のコマンドを実行します。

```bash
docker buildx prune -a
```

`-a` を付けない場合、手元に残っているイメージと共有しているキャッシュは削除されないため、次のビルドでも `CACHED` と表示されることがあります。`-a` を付けても、`docker pull` で取得したイメージはそのまま残り、ビルドで再利用されることがあります。

複数のビルダーを使っている場合は、ビルダーごとにキャッシュが分かれている点に注意してください。`docker buildx du` と `docker buildx prune` の対象になるのは、`docker buildx ls` でアスタリスク（`*`）が付いているビルダーです。一方、`docker build` は通常、デフォルトのビルダーを使います。確認や削除の対象を指定するには、`--builder <name>` を付けます。

## `--no-cache` を付けた場合は？

`docker build --no-cache .` を実行すると、ビルドの各ステップは改めて実行されます。ただし、[ベースイメージが再度ダウンロードされるとは限りません](https://docs.docker.com/build/building/best-practices/#use---no-cache-for-clean-builds)。

`alpine:3.21` をベースにした Dockerfile を、`docker-container` ドライバーの Buildx ビルダーで `--no-cache` を付けてビルドし、実際に確かめました。`RUN` 命令は再実行されましたが、`FROM` のステップは `CACHED` と表示されました。

ベースイメージの更新を確認する `--pull` を加えても、レイヤーは再ダウンロードされませんでした。タグが指すイメージは変わっておらず、そのレイヤーがすでに BuildKit のローカルキャッシュにあったためです。

## 空のキャッシュでビルドを試す

リポジトリをクローンしたばかりの同僚から、プロジェクトをビルドできないと言われたとします。自分の環境ではビルドできますが、それは手元のキャッシュのおかげかもしれません。問題を再現したいものの、ここ数日でたまったビルドキャッシュは消したくないところです。

まず、リポジトリを新しくクローンします。作業フォルダにコミットしていないファイルがあると、そのせいで問題に気づけないこともあるためです。次に、空のキャッシュを持つ一時的なビルダーを作成します。名前は、まだ使われていないものを選んでください。

```bash
docker buildx create --name clean-build --driver docker-container --bootstrap
```

新しくクローンしたフォルダで、このビルダーを使ってビルドします。

```bash
docker buildx build --builder clean-build .
```

ビルドしたイメージを `docker images` の一覧に表示したい場合は、ビルドコマンドに `--load` を付けます。

終わったら、一時的なビルダーをキャッシュごと削除します。

```bash
docker buildx rm clean-build
```

既存のビルダーとそのキャッシュには影響しません。

## キャッシュにしか残っていないとき

ビルドキャッシュを削除しても、本来は次のビルドに少し時間がかかるだけで済むはずです。ソフトウェアをビルドできなくなるようでは困ります。

StableBuild の [Docker ミラー](https://docs.stablebuild.com/ja/mirrors-and-caches/docker-mirror)は、ミラー経由で取得したイメージを保存します。上流でタグが差し替えられたり削除されたりしても、キャッシュが空のビルダーからでも、同じイメージを取得できます。

Docker ミラーは、[無料プランでも有料プランでも](/pricing)利用できます。
