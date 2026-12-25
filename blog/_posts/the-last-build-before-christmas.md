---
title: 今年最後のビルドを前に、2026年を振り返る
date: 2026-12-25
category: 記事
description: 2026年に起きた依存関係をめぐる出来事と、StableBuild の新機能や社外での活動を振り返ります。
hero: https://cdn.prod.website-files.com/6558cb02ceb72f12e74052f7/6b2cbd3027b002ed1c740acc_christmas_whalecube.png
en_url: https://www.stablebuild.com/blog/the-last-build-before-christmas
---

年が明ければ、今日のビルドも「去年のビルド」になります。

休み明けの仕事には、楽しみなこともいろいろあります。久しぶりに同僚と話したり、新しいプロジェクトを始めたり。年末に書いたコードを開いて、いったい何を考えていたのか思い出すのもそのひとつかもしれません。

ただ、そのコードがビルドできなくなった原因の調査は、できれば避けたいところです。ビルドに関しては、何も起きないのがいちばんです。

## 変化の多かった1年

2026年は、その「何も起きない」が難しい1年でした。

[MinIO のイメージが Docker Hub から消えた件](/blog/minio-images-disappeared-from-docker-hub)を取り上げ、代わりに Quay からプルする方法を紹介したのが9月です。その約2週間後には、[Quay でも認証なしのプルができなくなりました](/blog/minio-pulls-from-quay-now-return-unauthorized)。

依存関係の消失やサービス障害、ソフトウェアサプライチェーン攻撃が相次ぎ、上流の状況がいかに早く変わるかを何度も思い知らされた年でした。

## 今年追加した機能

今年は、StableBuild で保存できる依存関係の種類を増やすことに力を入れてきました。新たに加わったのは、[Amazon ECR Public](/blog/cache-amazon-ecr-public-images-with-stablebuild)、[Microsoft Container Registry](/blog/cache-microsoft-container-registry-images-with-stablebuild)、[HashiCorp の APT リポジトリ](/blog/pin-hashicorp-apt-packages-with-stablebuild)などです。パッケージやコンテナイメージに加えて、[Hugging Face の AI モデル](/blog/stablebuild-now-supports-hugging-face-for-reproducible-ai-model-downloads)にも対応しました。

[公開 API キー](/blog/public-api-keys-for-reproducible-open-source-builds)も追加しました。オープンソースプロジェクトが保存した依存関係を、リポジトリをクローンした人なら誰でも利用できます。

Enterprise プランには、[ソフトウェア部品表（SBOM）の生成機能](/blog/record-build-dependencies-with-stablebuild-sbom)が加わりました。特定のビルドが StableBuild のミラー経由でどの依存関係を取得したかを記録します。最終成果物に残らないものも対象です。

## 社外での活動

9月に、StableBuild は [SORACOM のテクノロジーパートナー](/blog/stablebuild-is-now-a-soracom-technology-partner)になりました。IoT デバイスの保守では、同じソフトウェアを次にビルドするまでに、年末年始の休みよりはるかに長い期間が空くこともあります。

11月には、Reproducible Builds の「[Success Stories](https://reproducible-builds.org/success-stories/)」に StableBuild が掲載されました。Reproducible Builds は、ソフトウェアのビルドの再現性を確保し、バイナリが本当に公開ソースコードから作られたものかを誰でも確かめられる状態を目指すプロジェクトです。そこに名を連ねることができ、誇りに思います。

CircleCI の[オンラインセミナー「詳解CircleCI」](/blog/circleci-webinar-pin-dependencies-by-date)にも登壇しました。12月には、CEO の木本真理究が、ストックホルムで開かれたスウェーデン王立工科大学（KTH）の [KTH Software Research Meetup](https://www.stablebuild.com/blog/stablebuild-at-the-kth-software-research-meetup) に日本からリモートで参加し、「StableBuild: A Time Machine for Package Registries」と題して発表しました。

## 2027年に向けて

来年は、対応するレジストリやリポジトリをさらに増やし、オープンソースコミュニティとの関わりにもっと時間をかけたいと考えています。対応してほしいものがあれば、[support@stablebuild.com](mailto:support@stablebuild.com) または [r/StableBuild](https://www.reddit.com/r/StableBuild/) までお気軽にお知らせください。

お客様やパートナーの皆さま、StableBuild を試してくださった方、不具合の報告や改善の提案をくださった方、そして1年を通じて活動を見守ってくださった方に、心より感謝いたします。

来年も、皆さまのビルドを支える依存関係を保存していきます。2027年最初のビルドが、2026年最後のビルドと同じくらい何事もなく終わりますように。

それでは、よいお年をお迎えください。

StableBuild チーム一同
