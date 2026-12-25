---
title: 2026年の振り返りと年末のご挨拶
date: 2026-12-25
category: 記事
description: 2026年に相次いだ依存関係をめぐる出来事と、StableBuild に追加した機能、社外での活動を振り返り、年末のご挨拶を申し上げます。
hero: https://cdn.prod.website-files.com/6558cb02ceb72f12e74052f7/6b2cbd3027b002ed1c740acc_christmas_whalecube.png
en_url: https://www.stablebuild.com/blog/the-last-build-before-christmas
---

2026年も残すところあとわずかとなりました。本年は StableBuild をご利用いただき、誠にありがとうございました。

今年は、1月に[ステイブルビルド合同会社](/company.html)を設立し、8月には創業者の木本真理究が株式会社ソラコムを退職して、StableBuild にフルコミットする体制になりました。9月には [StableBuild の日本語版](/blog/stablebuild-launch)を公開しました。設立1年目の締めくくりとして、依存関係をめぐるこの1年の出来事と、弊社の取り組みを振り返ります。

## 依存関係をめぐる主な出来事

ビルドに必要なものが突然取得できなくなったり、改ざんされたりする出来事が相次いだ1年でした。このブログでも、次のような話題を取り上げました。

- **8月**：GitHub で8時間近く続く障害が発生し、Actions や API など[多くのサービスに影響が出ました](/blog/protect-your-builds-from-github-outages-with-a-file-cache)
- **9月**：MinIO のイメージが [Docker Hub から消え](/blog/minio-images-disappeared-from-docker-hub)、代わりの取得元だった Quay でも、翌月には[認証なしのプルができなくなりました](/blog/minio-pulls-from-quay-now-return-unauthorized)
- **10月**：PHP の重大な脆弱性 [PHP2Shell](/blog/php2shell-what-the-critical-php-vulnerabilities-mean-for-reproducible-builds) が公表され、同じ日に PyPI で[改ざんされた LiteLLM](/blog/php2shell-vs-litellm-when-to-update-dependencies) が公開されました
- **11月**：Microsoft の ONNX Runtime のリポジトリが、予告なく [GitHub から一時的に消えました](/blog/onnx-runtime-disappeared-from-github-without-warning)
- **12月**：HashiCorp が CI システムで不審な動きを検知し、Terraform などの[自動アップグレードを控えるよう呼びかけました](/blog/pin-hashicorp-apt-packages-with-stablebuild)

どれも、アプリケーションのコードとは関係のないところで起きた変化です。必要な依存関係を保存し、更新する時期を自分たちで決められるようにしておくことの大切さを、改めて実感しました。

## 今年追加した主な機能

こうした変化に備えていただけるよう、今年は StableBuild で保存できる依存関係の範囲を広げました。あわせて、オープンソースプロジェクト向けの機能や、ビルドの内容を記録する機能も追加しました。

- **コンテナイメージ**：[Amazon ECR Public](/blog/cache-amazon-ecr-public-images-with-stablebuild) と [Microsoft Container Registry](/blog/cache-microsoft-container-registry-images-with-stablebuild) に対応しました
- **OS パッケージ**：[HashiCorp の APT リポジトリ](/blog/pin-hashicorp-apt-packages-with-stablebuild)に対応しました
- **AI モデル**：[Hugging Face](/blog/stablebuild-now-supports-hugging-face-for-reproducible-ai-model-downloads) から取得するモデルに対応しました
- **公開 API キー**：オープンソースのリポジトリをクローンした人なら誰でも、プロジェクトと[同じ依存関係を取得できるようになりました](/blog/public-api-keys-for-reproducible-open-source-builds)
- **SBOM（ソフトウェア部品表）**：ビルドが StableBuild 経由で取得した依存関係を、最終成果物に残らないものも含めて[記録・出力できるようになりました](/blog/record-build-dependencies-with-stablebuild-sbom)（Enterprise プラン）

## 社外での活動

9月には [SORACOM パートナースペースに加盟し](/blog/stablebuild-is-now-a-soracom-technology-partner)、[認定済テクノロジーパートナー](https://soracom.com/ja/news/20261210-certified-iot-partners)になりました。12月の[パートナー会](https://attendee.bizibl.tv/sessions/ser5QIQrekGA)では、ライトニングトーク（LT）で発表しました。IoT は、設置後のデバイスが何年も使われ続けるため、過去のソフトウェアを同じ依存関係でビルドし直せることが特に重要になる分野です。

11月には、ビルドの再現性向上を推進する Reproducible Builds プロジェクトの「[Success Stories](https://reproducible-builds.org/success-stories/)」に、StableBuild を掲載いただきました。大変光栄に思います。

同じく11月に、ベンチャーキャピタル Antler Japan のレジデンシープログラムに採択され、参加しました。感想は [note の記事](https://note.com/stablebuild/n/n2fd28ad9f764)にまとめています。スタートアップに取り組む方の参考になれば幸いです。

このほか、登壇の機会もいただきました。11月には CircleCI のオンラインセミナー「詳解CircleCI」の[第3回](/blog/circleci-webinar-pin-dependencies-by-date)と[第4回](/blog/testing-and-improving-stablebuild-with-circleci)で、代表の木本が、依存関係を日付で固定する方法と、SBOM の活用方法を紹介しました。12月にはスウェーデン王立工科大学（KTH）の [Software Research Meetup](https://www.stablebuild.com/blog/stablebuild-at-the-kth-software-research-meetup) にオンラインで登壇し、何年分ものパッケージリポジトリの履歴を効率よく保存する方法など、StableBuild を支える技術についてお話ししました。

## 2027年に向けて

来年も、対応するレジストリやリポジトリをさらに増やし、皆さまに安心してビルドを続けていただけるよう努めてまいります。オープンソースコミュニティとの関わりにも、これまで以上に力を入れていきたいと考えています。

「このリポジトリにも対応してほしい」といったご要望がございましたら、[support@stablebuild.com](mailto:support@stablebuild.com) までお気軽にお寄せください。

## 年末年始の休業について

年末年始の休業は、12月31日（木）から1月3日（日）までとさせていただきます。期間中にいただいたお問い合わせには、1月4日（月）以降、順次お返事いたします。

## おわりに

お客様やパートナーの皆さま、不具合のご報告や改善のご提案をくださった皆さま、本年は大変お世話になりました。心より御礼申し上げます。

年明け最初のビルドが、何事もなく通りますように。来年もどうぞよろしくお願いいたします。

それでは皆さま、よいお年をお迎えください。

ステイブルビルド合同会社 一同
