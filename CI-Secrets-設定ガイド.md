shilokuma-inc の iOS / macOS リポジトリで GitHub Actions が使う Secrets の一覧と、新規リポジトリを立ち上げるときの設定手順をまとめる。

## 全体像

Secrets は 2 層で管理している。

| 層 | 置き場所 | 性質 |
| --- | --- | --- |
| Organization Secrets | shilokuma-inc の Organization 設定 | 全リポジトリ共通。一度用意すれば使い回す |
| リポジトリ Secrets | 各リポジトリの Settings > Secrets | アプリ固有の値。**リポジトリごとに人力で用意する** |

同名の Secret が両方にある場合、**リポジトリ Secrets が Organization Secrets を上書きする**。`EXPORT_OPTIONS` はこの仕組みを利用して、自動署名用（org）を手動署名用（リポジトリ）で差し替えている。

## Organization Secrets

原則として設定済みで、新規リポジトリでは**アクセス許可を与えるだけ**でよい。

| Secret | 用途 | 取得元 | 更新が必要になるとき |
| --- | --- | --- | --- |
| `APPLE_API_KEY_BASE64` | App Store Connect API キー（`.p8`）を base64 化したもの | App Store Connect > Users and Access > Integrations | キーを失効させたとき |
| `APPLE_API_KEY_ID` | 上記キーの Key ID | 同上 | 同上 |
| `APPLE_API_ISSUER_ID` | 上記キーの Issuer ID | 同上 | 通常不要 |
| `APPLE_ID` | `altool` でのアップロードに使う Apple ID | — | アカウント変更時 |
| `APP_SPECIFIC_PASSWORD` | `altool` 用の App 用パスワード | appleid.apple.com > サインインとセキュリティ > App 用パスワード | 失効・再発行時 |
| `DISTRIBUTION_CERT_P12_BASE64` | Apple Distribution 証明書（`.p12`）を base64 化したもの | キーチェーンアクセスから書き出し | **証明書の有効期限切れ（1 年）** |
| `P12_PASSWORD` | 上記 `.p12` の書き出しパスワード | 書き出し時に自分で設定 | 証明書更新時 |
| `EXPORT_OPTIONS` | 自動署名用の `ExportOptions.plist` 全体 | — | 手動署名のリポジトリではリポジトリ側で上書きする |

### 新規リポジトリでの注意

Organization Secrets は作成時に**対象リポジトリを選択する方式**になっている。新しいリポジトリを作ったら、使う Secret それぞれについて対象に追加すること。

> **追加を忘れると値が空文字のまま CI に渡る。** その場で落ちずに後続ステップで不可解なエラーになるため、原因の特定に時間がかかる。ワークフロー側で空チェックを入れておくと切り分けが早い。

```yaml
if [ -z "$PROVISIONING_PROFILE_BASE64" ]; then
  echo "::error::PROVISIONING_PROFILE_BASE64 が空です。Secrets の設定を確認してください"
  exit 1
fi
```

### 証明書（`DISTRIBUTION_CERT_P12_BASE64`）の更新手順

有効期限は 1 年。切れると全リポジトリの配信が止まるので、期限前に更新する。

1. Apple Developer で Apple Distribution 証明書を作成し、ダウンロードしてキーチェーンに追加する
2. キーチェーンアクセスで証明書を右クリック > 「書き出す」で `.p12` として保存（このときのパスワードが `P12_PASSWORD`）
3. base64 にして Organization Secret を更新する

```bash
base64 -i distribution.p12 | pbcopy
```

## リポジトリ Secrets

手動署名を採用しているリポジトリで、**アプリごとに人力で用意が必要**なもの。

| Secret | 内容 |
| --- | --- |
| `PROVISIONING_PROFILE_BASE64` | App Store 用 Provisioning Profile（`.mobileprovision`）を base64 化したもの |
| `EXPORT_OPTIONS` | `signingStyle: manual` の `ExportOptions.plist` 全体（org の自動署名用を上書きする） |

### PROVISIONING_PROFILE_BASE64

1. Apple Developer > Certificates, Identifiers & Profiles > Profiles で新規作成
   - 種別: **App Store Connect**（Distribution）
   - App ID: 対象アプリの Bundle ID
   - 証明書: `DISTRIBUTION_CERT_P12_BASE64` に入れているものと**同じ** Apple Distribution 証明書
2. ダウンロードして base64 化し、リポジトリ Secret に登録する

```bash
base64 -i YourApp_AppStore.mobileprovision | pbcopy
```

### EXPORT_OPTIONS

plist 全体を Secret に入れる。他リポジトリの値をコピーし、**Bundle ID とプロファイル名の 2 箇所だけ**差し替えればよい。

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>method</key>
	<string>app-store-connect</string>
	<key>teamID</key>
	<string>XU74X3434S</string>
	<key>signingStyle</key>
	<string>manual</string>
	<key>signingCertificate</key>
	<string>Apple Distribution</string>
	<key>provisioningProfiles</key>
	<dict>
		<key>ここに Bundle ID</key>
		<string>ここにプロファイル名</string>
	</dict>
	<key>uploadSymbols</key>
	<true/>
	<key>destination</key>
	<string>export</string>
</dict>
</plist>
```

- `provisioningProfiles` に書くプロファイル名は、`PROVISIONING_PROFILE_BASE64` に入れたプロファイルと**同一**であること。ワークフローは同じプロファイルから名前を取り出して archive に渡すため、ここがズレると export で不一致になる
- `destination` が `export` なのは、IPA をローカルに書き出してから `altool` でアップロードするため

## 新規リポジトリのセットアップ手順

1. Organization Secrets の対象リポジトリに、新しいリポジトリを追加する
2. Apple Developer で App Store 用 Provisioning Profile を作成する
3. リポジトリ Secrets に `PROVISIONING_PROFILE_BASE64` と `EXPORT_OPTIONS` を登録する
4. `upload-develop.yml` / `upload-release.yml` を既存リポジトリからコピーし、プロジェクト名・スキーム名・`PRODUCT_NAME` を差し替える

## なぜ手動署名にするのか

`xcodebuild archive` に `-allowProvisioningUpdates` を渡して自動署名に任せると、**CI が実行されるたびに Apple Development 証明書が API 経由で新規作成される**。これが積み重なるとアカウントの証明書数上限に達し、archive が次のエラーで落ちる。

```
error: Choose a certificate to revoke. Your account has reached the maximum number of certificates.
```

証明書は Apple Developer アカウント全体で共有されるため、**1 つのリポジトリが上限を使い切ると他のアプリのビルドも巻き添えで落ちる**。Secrets で証明書とプロファイルを持ち込む手動署名にすれば、自動生成そのものが発生しなくなる。

## トラブルシューティング

| エラー | 原因 | 対処 |
| --- | --- | --- |
| `Your account has reached the maximum number of certificates` | 自動署名で証明書が作られ続けている | Apple Developer で `Created via API` の Development 証明書を revoke し、手動署名に移行する |
| `conflicting provisioning settings` | `CODE_SIGN_STYLE = Automatic` のまま `CODE_SIGN_IDENTITY` を手動指定している | 両方を手動署名に揃える。自動署名のまま署名 ID だけ固定することはできない |
| `does not support provisioning profiles` | `PROVISIONING_PROFILE_SPECIFIER` をコマンドライン引数で渡し、SPM のパッケージターゲットにも波及している | xcconfig に切り出し、`PROVISIONING_PROFILE_SPECIFIER_$(PRODUCT_NAME)` でアプリターゲットだけに当てる |
| Secret が空のまま進む | Organization Secret の対象リポジトリに追加されていない | Organization 設定で対象リポジトリを追加する |
| PR の CI は緑なのに配信が落ちる | PR の Archive チェックは `CODE_SIGNING_ALLOWED=NO` で署名処理を通らない | 署名に関わる変更はマージ後の `Upload/develop` まで結果を確認する |
| `The bundle version must be higher than the previously uploaded version` | 手動署名に切り替えると `ExportOptions` 経由のビルド番号自動採番が効かなくなる | ワークフローで `CURRENT_PROJECT_VERSION` を毎回一意な値に上書きする（例: `date -u +%Y%m%d.%H%M%S`） |

## 参考実装

- [ninjacord-ios](https://github.com/shilokuma-inc/ninjacord-ios) — `.github/workflows/upload-develop.yml`
- [prime-pick-ios](https://github.com/shilokuma-inc/prime-pick-ios) — 同上
