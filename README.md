# PowerPlatform-PowerAutomate-Dataverse-Image-Base64

Dataverse の画像列とファイル列を、Power Automate のクラウドフローから利用するサンプルです。

## 内容

ソリューション `Byobu` には、次のものが入っています。

| 種類 | 名前 | 内容 |
| :--- | :--- | :--- |
| クラウドフロー | `（画像列）Base64文字列・ファイル名・ファイルサイズを取得・ファイルコンテンツを取得、メールを送信` | 写真 (`ya_ourphoto`) の画像列を取得し、自分宛てのメールで送信する |
| クラウドフロー | `（ファイル列）Base64文字列・ファイル名・ファイルサイズ・ファイルコンテンツを取得、メールを送信` | ファイル (`ya_ourfile`) のファイル列を取得し、自分宛てのメールで送信する |
| キャンバスアプリ | `ファイル管理` | ファイルを登録、編集、削除する。添付した画像を Base64 の文字列に変換する |
| モデル駆動型アプリ | `写真管理`、`ファイル管理` | テーブルの行を管理する |

どちらのフローも、行の ID を入力して手動で実行します。

## インポートの手順

1. [Byobu_1_1_0_0.zip](Solutions/Byobu_1_1_0_0.zip) を環境にインポートします。
2. 接続参照に、次の 4つの接続を割り当てます。
   - Microsoft Dataverse
   - Office 365 Outlook
   - Office 365 ユーザー
   - HTTP with Microsoft Entra ID (事前承認)

   HTTP with Microsoft Entra ID の接続では、基本リソース URL と Azure AD リソース URI に、環境の URL (`https://<組織名>.crm7.dynamics.com` など) を指定します。
3. すべてのカスタマイズを公開します。

環境の URL は、フローが取得した行の `@odata.id` から組み立てます。フローを編集する必要はありません。

## 取得の方法の比較

フローでは、専用のアクションと Dataverse Web API の 2つの方法で同じ列を取得し、結果を比べられます。

| 項目 | [ファイルまたは画像をダウンロードする] | Web API (`GET .../<列>/$value`) |
| :--- | :--- | :--- |
| コネクタ | Microsoft Dataverse | HTTP with Microsoft Entra ID (事前承認) |
| 画像の大きさ (指定しない場合) | 縮小版 (144 x 144 ピクセル以下) | 縮小版 (144 x 144 ピクセル以下) |
| 元の画像の取得 | [画像サイズ] (`size`) に `full` を指定する | URL に `?size=full` を付ける |
| ファイル名と大きさ | 返さない | 応答ヘッダーの `x-ms-file-name` と `x-ms-file-size` で返す (画像の縮小版では返さない) |
| 種類 | 返さない (PNG の画像でも、`$content-type` は `application/octet-stream` になる) | 応答ヘッダーの `mimetype` で返す (画像の縮小版では返さない) |
| 必要な権限 | 行の読み取り (列のセキュリティが有効な場合は、列の読み取りも必要) | 同左 |

- 写真のフローは、専用のアクションでは `size` を指定せず、Web API では `?size=full` を付けています。そのため、専用のアクションの結果は縮小版、Web API の結果は元の画像です。メールには縮小版を使います。
- 元の画像を取得するには、画像列で [フルイメージを格納できる] を有効にしておく必要があります。無効の場合、`?size=full` を付けた Web API は 204 (No Content) を返します。
- 列に保存できる大きさの上限は、画像列が 30 MB、ファイル列が 10 GB です。このサンプルでは、画像列を 10 MB、ファイル列を 32 MB に設定しています。

1,200 x 800 ピクセルの PNG (3,303,801 バイト) を画像列に保存し、取得した結果は次のとおりです。どちらの方法でも、同じ大きさになりました。

| 大きさの指定 | 結果 |
| :--- | :--- |
| なし | 144 x 144 ピクセル、54,028 バイト |
| `full` | 1,200 x 800 ピクセル、3,303,801 バイト |

参考: [画像列データを使用する](https://learn.microsoft.com/ja-jp/power-apps/developer/data-platform/image-column-data)、[ファイル列データを使用する](https://learn.microsoft.com/ja-jp/power-apps/developer/data-platform/file-column-data)、[Microsoft Dataverse コネクタ](https://learn.microsoft.com/ja-jp/connectors/commondataserviceforapps/)

## キャンバスアプリで画像を Base64 に変換する

`ファイル管理` の編集画面では、添付したファイルをギャラリーに表示し、`Get` ボタンで Base64 の文字列に変換します。使用している式は次のとおりです。

添付ファイルのコントロールの `OnAddFile`:

```powerfx
ClearCollect(
    colFiles,
    AddColumns(
        DataCardValue4.Attachments,
        "Encoded",
        ""
    )
)
```

`Get` ボタンの `OnSelect`:

```powerfx
Patch(
    colFiles,
    ThisItem,
    {
        Encoded: Substitute(
            JSON(
                Image1.Image,
                JSONFormat.IncludeBinaryData
            ),
            """",
            ""
        )
    }
)
```

ギャラリーの `Items` には `colFiles` を指定します。

## 変更履歴

### 1.1.0.0

- フローに直接書いていた環境の URL をなくし、実行した環境の URL を使うようにしました。
- キャンバスアプリの編集画面から、式の説明を外しました。説明はこの README に移しました。
- キャンバスアプリで、削除の前に対象の名前を示して確認し、削除の結果を通知するようにしました。
- キャンバスアプリで、保存の結果を通知するようにしました。保存中は保存のボタンを押せません。

---

Copyright (c) 2023 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
