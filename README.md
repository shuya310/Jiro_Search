<p align="center">
  <img src="docs/images/icon.png" width="120" alt="アプリアイコン">
</p>

<h1 align="center">ラーメン二郎 直系店マップ</h1>

<p align="center">
  近くのラーメン二郎直系店を探すためのiOSアプリです。関東近郊の38店舗を掲載し、現在地からの距離と通常営業時間の目安を確認できます。
</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-26.0%2B-blue" alt="iOS 26.0+">
  <img src="https://img.shields.io/badge/Swift-SwiftUI-orange" alt="SwiftUI">
  <img src="https://img.shields.io/badge/License-MIT-green" alt="MIT License">
</p>

## 画面イメージ

| 店舗一覧 | 営業時間で絞り込み | 店舗詳細 |
|:---:|:---:|:---:|
| <img src="docs/images/list_all.png" width="60%" alt="店舗一覧"> | <img src="docs/images/list_open_only.png" width="60%" alt="通常営業時間内の店舗に絞り込み"> | <img src="docs/images/detail.png" width="60%" alt="店舗詳細"> |
| 現在地からの距離と通常営業時間の目安を表示します | 通常営業時間内の店舗に絞り込めます | 店舗の場所を地図で確認できます |

> スクリーンショットは東京駅を現在地として撮影しています。

## 掲載情報について

東京都、神奈川県、千葉県、埼玉県、茨城県、栃木県、群馬県の直系店を掲載しています。営業時間と定休日は登録された通常スケジュールに基づく目安です。祝日や臨時休業、売り切れによる早仕舞いは反映されないため、来店前に各店舗の公式Xで最新情報をご確認ください。公式Xへのリンクは、アカウントを登録している店舗の詳細画面に表示します。

## 機能

- 現在地から近い順に店舗を表示
- 通常営業時間内の店舗に絞り込み
- 最寄り駅、通常営業時間、定休日、地図を表示
- 店舗の場所をマップAppで開く
- 登録済み店舗の公式Xへのリンク

## 技術スタック

- SwiftUI
- CoreLocation（位置情報取得）
- MapKit（ジオコーディング、地図表示）
- Swift Concurrency（async/await）

## ファイル構成

```
Jiro_Search/
├── RamenJiro_Search/               # ソースコードと画像
│   ├── RamenJiro_SearchApp.swift   # アプリの起点
│   ├── StoreListView.swift         # 店舗一覧画面（距離順・営業中フィルター）
│   ├── StoreDetailView.swift       # 店舗詳細画面（地図・マップAppで開く）
│   ├── Store.swift                 # 店舗・営業時間のデータモデル
│   ├── SampleData.swift            # 関東近郊の直系店38店舗のデータ
│   ├── LocationManager.swift       # 現在地の取得
│   └── Assets.xcassets/            # アプリアイコンなど
├── RamenJiro_Search.xcodeproj/     # Xcodeのプロジェクト設定
├── RamenJiro-Search-Info.plist     # アプリの設定（位置情報の利用目的など）
├── docs/images/                    # README用の画像
├── LICENSE
└── README.md
```

## 動作要件

- iOS 26.0以降
- 位置情報の許可が必要
- Xcode 26以降（ビルドする場合）

## インストール方法

このアプリはApp Storeでは配信されていません。以下の手順で自分のiPhoneで実行できます。

1. このリポジトリをクローン
   ```bash
   git clone https://github.com/shuya310/Jiro_Search.git
   ```
2. `RamenJiro_Search.xcodeproj` をXcodeで開く
3. **Signing & Capabilities** の **Team** で自分のApple ID（Personal Team、無料）を選択
4. iPhoneを接続して実行
   - 初回は iPhone の **設定 → プライバシーとセキュリティ → デベロッパモード** をオンにしてください
   - 「信頼されていないデベロッパ」と表示された場合は **設定 → 一般 → VPNとデバイス管理** から信頼してください

## シミュレータで試す場合

シミュレータには実際のGPSがないため、位置情報を手動で設定します。

1. シミュレータのメニューバー → **Features** → **Location** → **Custom Location...**
2. 東京駅の座標を入力して **OK**
   - Latitude（緯度）: `35.6812`
   - Longitude（経度）: `139.7671`
3. アプリを再起動

位置情報が取得できない場合は、東京駅を基準に距離を表示します。距離が8000km以上と表示される場合は、シミュレータの位置情報が海外（サンフランシスコなど）になっていないか確認してください。

## 注意事項

営業時間・定休日は通常スケジュールの目安です。変更や臨時休業があるため、来店前に各店舗の公式Xで最新情報をご確認ください。

## 免責事項

このアプリは非公式のファンメイドアプリです。ラーメン二郎及び各店舗とは一切関係ありません。
掲載情報の正確性については保証いたしかねますので、必ず公式情報をご確認ください。

## ライセンス

[MIT License](LICENSE)

Copyright (c) 2026 shuya310
