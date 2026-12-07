---
title: StableBuild の CI を CircleCI に移行しました
date: 2026-12-07
category: 記事
description: StableBuild の CI を GitHub Actions から CircleCI に移行しました。テストを CI の設定から切り離していたため移行自体は数分で済み、途中で見つかった、CircleCI の環境でだけ表に出る Docker ミラーのバグも修正しました。CircleCI のウェビナー「詳解CircleCI #04」への登壇もあわせて紹介します。
hero: /blog/images/testing-and-improving-stablebuild-with-circleci.png
unlisted: true
---

弊社 StableBuild の CI を、11月に GitHub Actions から [CircleCI](https://circleci.com/) に移行しました。この記事では、移行してみて気づいたことと、その途中で見つかったバグについて共有したいと思います。CI の移行を考えている方の参考になればうれしいです。

まず前提の共有ですが、StableBuild は、Docker Hub や PyPI などの上流のサービスから依存関係を取得して、ミラー・キャッシュしています。ミラーやキャッシュが正しく動くかどうかは、お客様のビルドが実際に使っている上流のサービスに接続してみないとわかりません。そのため、弊社のテストの多くは、我々が管理していない外部のサービスに実際に接続する結合テストです。

移行そのものは数分で終わりました。（後述する、CircleCI の環境でだけ表に出る既存の小さなバグを直す時間は除きます）

## CircleCI を選んだ理由

個人的に、コードのホスティングから CI まで、すべてを GitHub に依存するのは避けたいと思っていました。GitHub Actions は GitHub のリポジトリでしか使えませんが、CircleCI は GitHub のほかに GitLab や Bitbucket などにも対応しているので、コードのホスティングを変えても、CI の設定は基本そのまま使い続けられます。テストを CI から独立させているのと同じように、CI もコードのホスティングから独立させておきたい、という考えです。

## CI から独立したテスト

Docker ミラーのテストでは、Docker Compose で弊社の Docker ミラーを起動し、Docker Hub などの上流のレジストリにあるイメージを、その Docker ミラー経由でプルしています。

こうした結合テストは、ローカルでも CI でも実行できるシェルスクリプト等として、CI の設定とは別に書いてあります。そのおかげで、テスト自体には手を入れずに CircleCI に移行できました。

## ジョブごとの実行環境

CI のジョブによって、必要なリソースはだいぶ違います。結合テストは Docker Compose でサービスを起動し、なかには Docker デーモンの設定を変えるものもあるので、仮想マシンで実行しています。

Docker デーモンの設定を変えるのは、テスト用の Docker ミラーがローカルで HTTP で動いているからです。そのままだと Docker がプルしてくれないので、ミラーのホスト名を [`insecure-registries`](https://docs.docker.com/reference/cli/dockerd/#insecure-registries) に登録して、デーモンを再起動しています。

一方、リンターは小さな Docker コンテナで十分です。CircleCI では、ジョブごとに実行環境と CPU・メモリの量を選べるので、ジョブに合わせて使い分けています。

また、以前の CI と同じく、結合テストを実行する前にコードベースのどこが変わったかを確認して、関係するテストだけを実行しています。たとえば PyPI ミラーを変更したときは、Docker ミラーのテストを回す必要は基本ありません。仕組みはシンプルで、各ジョブの最初に `git diff` で master ブランチとの差分を見て、関係するファイルに変更がなければ `circleci-agent step halt` でジョブを成功扱いのまま終了しています。

さらに、より重い結合テストも CI で実行するようにしました。こちらは大きめの仮想マシンで動かしていて、必要なときに手動で実行できます。

## Docker Hub のリダイレクトと Authorization ヘッダー

移行の途中で、既存の Docker ミラーのテストの1つが失敗するようになりました。

Docker Hub は、イメージのレイヤーを要求されると、別のダウンロード用 URL にリダイレクトすることがあります。このとき弊社のコードは、Docker Hub のトークンが入った Authorization ヘッダーを、リダイレクト先にもそのまま送っていました。

これまでの環境では、リダイレクト先が Amazon CloudFront で、CloudFront はトークンを無視していたので問題になっていませんでした。ところが CircleCI からだと、Docker Hub は Amazon S3 にリダイレクトしてきて、S3 はこのリクエストを HTTP 400 で拒否しました。Docker Hub は、リクエストの送信元によってダウンロード用のホストを使い分けているように見えます。

現在の [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec/blob/main/spec.md) では、明示的に設定されていない限り、クライアントはホストをまたいで Authorization ヘッダーを転送してはならない、と定められています。弊社の Docker ミラーも、Authorization ヘッダーを転送せずにリダイレクトをたどるように修正しました。同じテストを別の環境で動かしただけで見つかったバグでした。

## 今後のテスト

StableBuild が対応するパッケージリポジトリやコンテナレジストリを増やしていくにつれて、テストも増やしていく必要があります。テストを CI サービスから独立させておけば、テストを動かす環境を変えても、テストを書き直さずに済みます。今のところ、CircleCI は弊社に合っていると思います。

今回の Docker Hub の件で、同じコードを違う条件でテストすることの大切さを改めて実感しました。お客様は、上流のサービスとのやり取りを StableBuild に任せてくださっています。上流の挙動が我々の想定と少し違っていても、StableBuild はきちんと動き続けなければいけません。

## CircleCI のウェビナーへの登壇

ちなみに、11月30日には、CircleCI のオンラインセミナー「詳解CircleCI」の第4回「CIのセキュリティを仕組みにする ― 配る・絞る・外せなくする・後から追う」に、[第3回](/blog/circleci-webinar-pin-dependencies-by-date)に続いて筆者（StableBuild CEO の木本）が登壇しました。前半では CircleCI の岡本秀高さんが、セキュリティ対策を組織の仕組みにする方法を解説してくださいました。StableBuild のパートでは最後の「後から追う」を取り上げ、ビルドが取得した依存関係から SBOM を作り、新しい脆弱性やマルウェアの報告と照合する方法を紹介しました。

録画は CircleCI の YouTube チャンネルで公開されていて、StableBuild のパートは [27分ごろ](https://youtu.be/A12EQo_vGTo?t=1620)からです。スライドは [Docswell](https://www.docswell.com/s/circleci-japan/K9NX17-2026-11-30-171339) で見られます。SBOM 機能については、[紹介記事](/blog/record-build-dependencies-with-stablebuild-sbom)で詳しく説明しています。

<div style="position: relative; padding-top: 56.25%; margin-bottom: 24px"><iframe src="https://www.youtube-nocookie.com/embed/A12EQo_vGTo" title="CIのセキュリティを仕組みにする 配る・絞る・外せなくする・後から追う ＜詳解CircleCI #04＞" style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0; border-radius: 16px" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" loading="lazy" allowfullscreen></iframe></div>

ご自身のビルドを上流のサービスに左右されにくくしたい方は、ぜひ StableBuild の[無料プランと有料プラン](/pricing)をご覧ください。
