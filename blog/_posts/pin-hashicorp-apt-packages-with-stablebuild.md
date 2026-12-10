---
title: StableBuild で HashiCorp の APT パッケージを固定する
date: 2026-12-10
category: 記事
description: StableBuild が HashiCorp の APT リポジトリに対応しました。Ubuntu や Debian のパッケージと同じ日時にリポジトリを固定し、Terraform などのアップグレードのタイミングを管理できます。
hero: https://cdn.prod.website-files.com/6558cb02ceb72f12e74052f7/6b1a0ed2c5dac0f61c958eed_2hashicorp_icecube.png
en_url: https://www.stablebuild.com/blog/pin-hashicorp-apt-packages-with-stablebuild
---

StableBuild が [HashiCorp の APT リポジトリ](https://apt.releases.hashicorp.com/)に対応しました。Terraform、Vault、Consul、Packer などのツールを、Ubuntu や Debian のパッケージと同じ固定日時を指定して、リポジトリのスナップショットからインストールできるようになりました。

HashiCorp は、[12月7日のセキュリティ情報](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844/1)で、Terraform やプロバイダー、その他の HashiCorp 製ソフトウェアの自動アップグレードを一時的に控えるよう推奨しました。12月8日にも改めて同じ呼びかけを行いました。

12月9日の更新では、ユーザー自身が管理・運用する製品は今回の不正アクセスの影響を受けていないことを確認したと発表しました。また、調査対象となったリリースやプロバイダーについても、整合性チェックで問題が見つからなかったと報告しています。ただし、自動アップグレードを控えるよう勧めた先の案内は、明示的には撤回されていません。

## StableBuild でアップグレードを管理する

HashiCorp の APT リポジトリから Terraform をインストールする、次のような Dockerfile を考えてみましょう。

```dockerfile
RUN apt update && apt install -y terraform
```

ビルドキャッシュを使わずに2回ビルドを行い、その間に HashiCorp が新しいバージョンを公開した場合、Dockerfile を変更していなくても、2回目のビルドでは新しいバージョンがインストールされる可能性があります。

パッケージのバージョンを明示的に指定すれば、そのバージョンがリポジトリに残っている限り、これを防ぐことができます。StableBuild では、APT リポジトリ全体を特定の日時に固定することで、パッケージごとにバージョンを指定しなくても、同じバージョンを引き続き利用できます。

これは Terraform の[依存関係ロックファイル](https://developer.hashicorp.com/terraform/language/files/dependency-lock)を補完する仕組みです。ロックファイルにはプロバイダーのバージョンとチェックサムが記録されますが、Terraform 本体のバージョンは固定されません。

HashiCorp のミラーは Ubuntu 22.04、Ubuntu 24.04、Debian 13 に対応しており、amd64 と arm64 の両方で利用できます。

[OS パッケージレジストリのドキュメント](https://stablebuild.gitbook.io/stablebuild-docs/docs/ja/mirrors-and-caches/os-package-registry-ubuntu-debian-alpine)に従って、StableBuild のダッシュボードで Ubuntu または Debian のリポジトリページを開き、固定日時を指定して、既存のリポジトリに加えて HashiCorp を選択します。`sb-apt.sh` をダウンロードし、Dockerfile と同じディレクトリに配置します。

次の例では、Debian 13 と `2026-12-08T04:40:01Z` のスナップショットを使用します。このスナップショットには、今回のセキュリティインシデントの影響を受けていないパッケージが含まれています。

```dockerfile
FROM debian:13

ARG SB_API_KEY
ARG APT_PIN_DATE=2026-12-08T04:40:01Z

COPY ./sb-apt.sh /opt/sb-apt.sh
RUN bash /opt/sb-apt.sh load-apt-sources debian hashicorp

RUN apt update && apt install -y terraform
```

StableBuild の API キーを使ってイメージをビルドし、インストールされたバージョンを確認します。

```bash
docker build --build-arg SB_API_KEY=<your-api-key> -t terraform-pinned .
docker run --rm terraform-pinned terraform version
```

amd64 でテストしたところ、固定したリポジトリから Terraform v1.17.3 が直接インストールされました。

非公開の API キーを使用する場合は、ビルドしたイメージと、それに関連するビルドキャッシュやメタデータも非公開にしてください。

## 自分のタイミングでアップグレードする

ビルドを自動化しても、依存関係のアップグレードまで自動化する必要はありません。固定日時をバージョン管理しておけば、新しいバージョンのパッケージを取り入れるタイミングを自分で決め、テストしたうえでアップグレードできます。

HashiCorp の APT リポジトリの固定は、無料の Community プランでも利用できます。[無料アカウントを作成](/pricing)して、次のビルドで試してみてください。
