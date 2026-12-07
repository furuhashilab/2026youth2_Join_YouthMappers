# recruitment（他大学への勧誘）

他大学の学生団体に向けた勧誘文面と説明資料の置き場です。

| ファイル | 内容 |
| --- | --- |
| `messages.md` | 勧誘文面（SNSのDM版・メール版）の第一案 |
| `flyer.html` | 説明資料（A4縦・2ページ）の原稿。文章やレイアウトはここを直します |
| `YouthMappersAGU_recruitment_draft1.pdf` | `flyer.html` から作った PDF（第一案） |

## デザイン

説明資料のデザインは[デジタル庁デザインシステム（β版）](https://design.digital.go.jp/)に準拠しています。

- 色・書体などのデザイントークンは [@digital-go-jp/design-tokens](https://www.npmjs.com/package/@digital-go-jp/design-tokens) v2.1.0 から、使う値だけを `flyer.html` の `:root` に抜き出しています。
  - キーカラー Blue 900（#0017C1）
  - 本文 Solid Gray 800（#333333）
  - 書体 Noto Sans JP
- 見出し（chip・rule）、通知バナー、テーブルの表示は、公式のHTML実装例（digital-go-jp/design-system-example-components-html）の指定に合わせています。
- 色を足すときは、デザイントークンにある色だけを使ってください。

## 直し方

1. 文面（DM版・メール版）は `messages.md` を直します。差し替え欄は `［…］` で囲みます。
2. 説明資料は `flyer.html` を直します。1ページ目は `#page1`、2ページ目は `#page2` です。
3. 説明資料を直したら PDF を作り直します（Windows・Google Chrome の場合）。

```powershell
cd recruitment
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --disable-gpu --no-pdf-header-footer --virtual-time-budget=5000 --print-to-pdf="$PWD\YouthMappersAGU_recruitment_draft1.pdf" "file:///$PWD/flyer.html"
```

4. PDF が **ちょうど2ページ** になっているか、文字が切れていないかを確認します。ブラウザで `flyer.html` を開き、各ページの下端に文字がはみ出していないかを見ます（ページは `overflow: hidden` のため、はみ出した文字は消えて見えなくなります）。
5. 完成版にするときは、ファイル名とバッジの「第一案」を更新します。

## 公開範囲

勧誘文面と説明資料は、このリポジトリの中でだけ確認できるようにしています（GitHub Pages では公開していません）。

## 掲載しないもの

- 個人の連絡先（個人のメールアドレス・電話番号・個人SNS）
- 相談候補の団体名などの内部情報（Issue やゼミ内で管理）
