---
title: StableBuild の CI を CircleCI に移行しました
date: 2026-12-07
category: 記事
description: StableBuild の CI を GitHub Actions から CircleCI に移行しました。テストを CI の設定から切り離していたため移行自体は数分で済み、途中で見つかった、CircleCI の環境でだけ表に出る Docker ミラーのバグも修正しました。CircleCI のウェビナー「詳解CircleCI #04」への登壇もあわせて紹介します。
hero: /blog/images/testing-and-improving-stablebuild-with-circleci.png
unlisted: true
---

StableBuild のテストの多くは、コンテナレジストリやパッケージリポジトリなど、私たちが管理していない外部のサービスを相手にしています。StableBuild のミラーやキャッシュが、お客様のビルドが依存しているのと同じ上流のサービスで正しく動くことを確かめるためです。

11月、こうしたテストを動かす CI を GitHub Actions から [CircleCI](https://circleci.com/) に移行しました。CircleCI の環境でだけ表に出る、以前からあった小さなバグを直す時間を除けば、移行そのものは数分で終わりました。

## CI から独立したテスト

Docker ミラーのテストでは、Docker Compose でサービスを起動し、Docker Hub などの上流のレジストリから StableBuild 経由でイメージをプルします。

こうしたスモークテストは、ローカルでも CI でも実行できる独立したシェルスクリプトとして書いてあります。テストを CI の設定から切り離していたので、テスト自体には手を入れずに CircleCI へ移行できました。

## ジョブごとの実行環境

CI のジョブが必要とするリソースは、ジョブによってまちまちです。スモークテストは Docker Compose でサービスを起動し、なかには Docker デーモンの設定を変えるものもあるので、仮想マシンで実行しています。一方、リンターは小さな Docker コンテナで十分に動きます。CircleCI では、ジョブごとに実行環境と、割り当てる CPU とメモリの量を選べます。

スモークテストの前に、コードベースのどこが変わったかを確認するのは以前と同じです。たとえば PyPI ミラーを変更しただけなら、Docker ミラーのテストを実行する必要はまずありません。

また、結合テストも CI で実行するようにしました。こちらは大きめの仮想マシンで動かし、必要なときに手動で実行できます。

## Docker Hub のリダイレクトと Authorization ヘッダー

移行の途中で、以前からある Docker ミラーのテストの1つが失敗するようになりました。Docker Hub は、イメージのレイヤーを要求されると、別のダウンロード用 URL にリダイレクトすることがあります。このとき StableBuild のコードは、Docker Hub のトークンが入った Authorization ヘッダーを、リダイレクト先にもそのまま送っていました。

これまでの環境では、リダイレクト先が Amazon CloudFront で、CloudFront はトークンを無視していたため問題になりませんでした。ところが CircleCI からのリクエストでは、Docker Hub は Amazon S3 にリダイレクトし、S3 はこのリクエストを HTTP 400 で拒否しました。Docker Hub は、リクエストの送信元によってダウンロード用のホストを使い分けているようです。

現在の [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/main/spec.md) では、明示的に設定されていない限り、クライアントはホストをまたいで Authorization ヘッダーを転送してはならない、と定めています。StableBuild の Docker ミラーも、Authorization ヘッダーを転送せずにリダイレクトをたどるように修正しました。同じテストを別の環境で動かしただけで見つかったバグでした。

## 今後のテスト

StableBuild が対応するパッケージリポジトリやコンテナレジストリが増えれば、テストもそれに合わせて増やしていく必要があります。テストを CI サービスから独立させておけば、周りのインフラを変えても、テスト自体を書き直さずに済みます。今のところ、CircleCI は StableBuild に合っていると感じています。

今回の Docker Hub の件では、同じコードを違う条件でテストすることの大切さも改めて実感しました。お客様は、上流のサービスとのやり取りを StableBuild に任せています。上流の挙動が私たちの想定と少し違っていても、StableBuild はきちんと動き続けなければなりません。

## CircleCI のウェビナーへの登壇

11月30日には、CircleCI のオンラインセミナー「詳解CircleCI」の第4回「CIのセキュリティを仕組みにする ― 配る・絞る・外せなくする・後から追う」に、[第3回](/blog/circleci-webinar-pin-dependencies-by-date)に続いて StableBuild CEO の木本真理究が登壇しました。前半では CircleCI の岡本秀高さんが、セキュリティ対策を組織の仕組みにする方法を解説しました。StableBuild のパートでは最後の「後から追う」を取り上げ、ビルドが取得した依存関係から SBOM を作り、新しい脆弱性やマルウェアの報告と照合する方法を紹介しました。

録画は CircleCI の YouTube チャンネルで公開されていて、StableBuild のパートは [27分ごろ](https://youtu.be/A12EQo_vGTo?t=1620)からです。スライドは [Docswell](https://www.docswell.com/s/circleci-japan/K9NX17-2026-11-30-171339) で公開されています。SBOM 機能については、[紹介記事](/blog/record-build-dependencies-with-stablebuild-sbom)で詳しく説明しています。

<div style="position: relative; padding-top: 56.25%; margin-bottom: 24px"><iframe src="https://www.youtube-nocookie.com/embed/A12EQo_vGTo" title="CIのセキュリティを仕組みにする 配る・絞る・外せなくする・後から追う ＜詳解CircleCI #04＞" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0; border-radius: 16px" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" loading="lazy" allowfullscreen></iframe></div>

ご自身のビルドを上流のサービスに左右されにくくしたい方は、StableBuild の[無料プランと有料プラン](/pricing)をご覧ください。
