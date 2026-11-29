# recruitment（他大学への勧誘）

他大学の学生団体に向けた勧誘文面と説明資料の置き場です。

| ファイル | 内容 |
| --- | --- |
| `index.html` | GitHub Pages の公開ページ（活動概要・DM版・メール版・説明資料へのリンク） |
| `flyer.html` | 説明資料（A4縦・2ページ）の原稿。文章やレイアウトはここを直します |
| `YouthMappersAGU_recruitment_draft1.pdf` | `flyer.html` から作った PDF（第一案） |

## 直し方

1. 文面（DM版・メール版）は `index.html` の `#dm` と `#email` の部分を直します。差し替え欄は `<span class="ph">［…］</span>` で囲みます。
2. 説明資料は `flyer.html` を直します。1ページ目は `#page1`、2ページ目は `#page2` です。
3. 説明資料を直したら PDF を作り直します（Windows・Google Chrome の場合）。

```powershell
cd recruitment
& "C:\Program Files\Google\Chrome\Application\chrome.exe" --headless=new --disable-gpu --no-pdf-header-footer --virtual-time-budget=5000 --print-to-pdf="$PWD\YouthMappersAGU_recruitment_draft1.pdf" "file:///$PWD/flyer.html"
```

4. PDF が **ちょうど2ページ** になっているか、文字が切れていないかを確認します。ブラウザで `flyer.html` を開き、各ページの下端に文字がはみ出していないかを見ます（ページは `overflow: hidden` のため、はみ出した文字は消えて見えなくなります）。
5. 完成版にするときは、ファイル名とバッジの「第一案」を更新します。

## 掲載しないもの

- 個人の連絡先（個人のメールアドレス・電話番号・個人SNS）
- 相談候補の団体名などの内部情報（Issue やゼミ内で管理）
