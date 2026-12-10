---
title: StableBuild で HashiCorp の APT パッケージを固定する
date: 2026-12-10
category: 記事
description: StableBuild が HashiCorp の APT リポジトリに対応しました。Terraform などを Ubuntu や Debian のパッケージと同じ日時で固定し、アップグレードするタイミングを自分たちで決められます。
hero: https://cdn.prod.website-files.com/6558cb02ceb72f12e74052f7/6b1a0ed2c5dac0f61c958eed_2hashicorp_icecube.png
en_url: https://www.stablebuild.com/blog/pin-hashicorp-apt-packages-with-stablebuild
---

StableBuild が [HashiCorp の APT リポジトリ](https://apt.releases.hashicorp.com/)に対応しました。Terraform、Vault、Consul、Packer などを、Ubuntu や Debian のパッケージと同じ固定日時のスナップショットからインストールできます。

HashiCorp は12月7日（米国時間）、CI システムで不審な動きを検知したとして[セキュリティ情報](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844/1)を公開し、Terraform やプロバイダーなど HashiCorp 製ソフトウェアの自動アップグレードを一時的に控えるよう呼びかけました。翌8日の更新でも、同じ呼びかけを繰り返しています。

9日の更新では、Terraform や Vault など、利用者が自ら運用する製品には影響がなく、検証したリリースやプロバイダーにも問題は見つからなかったと報告しています。ただし、自動アップグレードを控えるようにという推奨自体は、本記事の執筆時点でも取り下げられていません。

## リポジトリ全体の日時固定

HashiCorp の APT リポジトリから Terraform をインストールする Dockerfile は、たとえば次のようになります。

```dockerfile
RUN apt update && apt install -y terraform
```

この Dockerfile では、ビルドした時点でリポジトリにある最新の Terraform がインストールされます。前回のビルドのあとに HashiCorp が新しいバージョンを公開していれば、Dockerfile を変えていなくても、キャッシュなしでビルドし直したときには新しいバージョンが入ります。

パッケージのバージョンを指定すれば防げますが、それもそのバージョンがリポジトリに残っている間だけです。StableBuild なら APT リポジトリ全体をある日時の状態に固定できるので、パッケージを1つずつバージョン指定しなくても、同じバージョンを使い続けられます。

HashiCorp はセキュリティ情報の中で、Terraform の[依存関係ロックファイル](https://developer.hashicorp.com/terraform/language/files/dependency-lock)を使うことも勧めています。ただ、ロックファイルに記録されるのはプロバイダーのバージョンとチェックサムで、Terraform 本体のバージョンは固定されません。ロックファイルと StableBuild を組み合わせれば、プロバイダーと Terraform 本体の両方を固定できます。

## 使い方

HashiCorp のミラーは、Ubuntu 22.04、Ubuntu 24.04、Debian 13 の amd64 と arm64 に対応しています。2026年12月8日以降のスナップショットで利用できます。

[OS パッケージレジストリのドキュメント](https://stablebuild.gitbook.io/stablebuild-docs/docs/ja/mirrors-and-caches/os-package-registry-ubuntu-debian-alpine)の手順に沿って、StableBuild のダッシュボードで Ubuntu または Debian のページを開き、固定日時を選んでから、いま使っているリポジトリに加えて HashiCorp を選択します。あわせて `sb-apt.sh` をダウンロードし、Dockerfile と同じディレクトリに置いてください。

次の例では、Debian 13 と `2026-12-08T04:40:01Z`（日本時間12月8日13時40分）のスナップショットを使います。このスナップショットに含まれる HashiCorp のパッケージは、今回のインシデントの影響を受けていません。

```dockerfile
FROM debian:13

ARG SB_API_KEY
ARG APT_PIN_DATE=2026-12-08T04:40:01Z

COPY ./sb-apt.sh /opt/sb-apt.sh
RUN bash /opt/sb-apt.sh load-apt-sources debian hashicorp

RUN apt update && apt install -y terraform
```

StableBuild の API キーを渡してイメージをビルドし、インストールされた Terraform のバージョンを確認します。

```bash
docker build --build-arg SB_API_KEY=<your-api-key> -t terraform-pinned .
docker run --rm terraform-pinned terraform version
```

手元の amd64 環境で試したところ、固定したリポジトリから Terraform v1.17.3 がインストールされました。

非公開の API キーを使う場合は、ビルドしたイメージだけでなく、ビルドキャッシュやメタデータも公開しないでください。`--build-arg` で渡した API キーは、イメージの履歴などに残ることがあります。

## 計画的なアップグレード

ビルドを自動化したからといって、依存関係のアップグレードまで自動にする必要はありません。固定日時を Dockerfile に書いてバージョン管理しておけば、新しいバージョンをいつ取り込むかを自分たちで決め、テストしてから切り替えられます。

HashiCorp の APT リポジトリの固定は、無料の Community プランでも使えます。[アカウントを作成](/pricing)して、次のビルドでぜひ試してみてください。
