## 伊東アツシ / BoxPistols

Product Engineer（Frontend）。調べるところから設計・実装・公開までを一人で通します。
React / Next.js / TypeScript、デザインシステム、AI を使った開発の進め方が主な領域です。

Product engineer in Tokyo. Frontend, design systems, and AI-assisted development.

[Zenn](https://zenn.dev/ait) · [X @AsagiriDesign](https://x.com/AsagiriDesign) · [Asagiri Design](https://agd.minim.ne.jp/)

MUI の公式ドキュメントにコントリビュート。v9 で反映されなくなっていたデモの文字色を、12か所直しました。<br>
Contributed to the MUI docs: fixed text colors in 12 places across the demos that had stopped applying in v9.<br>
https://github.com/mui/material-ui/pull/50077

### 見て触れるもの

<table>
<tr>
<td width="50%" valign="top">
<a href="https://maboroshi-line.vercel.app/"><img src="assets/maboroshi-line.jpg" alt="まぼろし線の画面。夜の港町に灯台と赤れんがの倉庫がある" width="100%"></a>
<br><b><a href="https://github.com/BoxPistols/maboroshi-line">まぼろし線</a></b>
<br>架空の8つの世界を汽車で旅するブラウザの3D景色。時刻で朝から夜へ移り、世界ごとに音楽が変わる。HTML 1枚で動く
<br><a href="https://maboroshi-line.vercel.app/">デモ</a> · Three.js · WebGL2
</td>
<td width="50%" valign="top">
<a href="https://harbor-depth-3d-threejs.netlify.app/"><img src="assets/harbor-depth.jpg" alt="港の水深管理の画面。3Dの港と区画ごとの水深の判定が並ぶ" width="100%"></a>
<br><b><a href="https://github.com/BoxPistols/harbor-depth-3d-threejs">港の水深管理（3D）</a></b>
<br>港の区画ごとに、必要な水深を下回るかを3Dの海底で確かめる業務画面の試作。航跡の再生、展示会向けの見せ方、潜る画面つき。データは架空
<br><a href="https://harbor-depth-3d-threejs.netlify.app/">デモ</a> · Three.js · React · TypeScript
</td>
</tr>
</table>

### すぐ使える道具

<table>
<tr>
<td width="50%" valign="top">
<a href="https://boxpistols.github.io/ux-writing-dead-cliche/"><img src="assets/dead-cliche.jpg" alt="dead-cliche の画面。入れた文章から決まり文句を見つけ、書き換え例を出している" width="100%"></a>
<br><b><a href="https://github.com/BoxPistols/ux-writing-dead-cliche">dead-cliche</a></b>
<br>AI が日本語の文章に持ち込む決まり文句を見つけて、書き換え例を出す辞書と道具。CLI・textlint・Claude Code から使える
<br><a href="https://boxpistols.github.io/ux-writing-dead-cliche/">ブラウザで試す</a> · <a href="https://www.npmjs.com/package/textlint-rule-ux-writing-dead-cliche">npm</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/BoxPistols/hachibu"><img src="https://github.com/BoxPistols/hachibu/raw/main/docs/images/demo.gif" alt="Hachibu の動き。Mac の画面の上に Claude Code の使用量が細い帯で出ている" width="100%"></a>
<br><b><a href="https://github.com/BoxPistols/hachibu">Hachibu</a></b>
<br>Claude Code のモデル・effort・使用量の残りを、Mac の画面の上に細い帯で出し続けるアプリ。いちいち確かめに行かずに済む
<br><a href="https://cc-hachibu.vercel.app/">紹介ページ</a> · Swift · macOS
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://nanyo-prompt.vercel.app/"><img src="https://github.com/BoxPistols/nanyo-prompt-app/raw/main/docs/images/screenshot.png" alt="南陽市プロンプト集の画面" width="100%"></a>
<br><b><a href="https://github.com/BoxPistols/nanyo-prompt-app">南陽市 生成AIプロンプト集</a></b>
<br>山形県南陽市が公開するプロンプトの実例を検索し、入力欄を埋めてそのまま使える Web アプリ。市の許諾を得て作り、元データを毎日同期
<br><a href="https://nanyo-prompt.vercel.app/">デモ</a> · React · Vite
</td>
<td width="50%" valign="top">
<b>ほかに公開しているもの</b>
<br><a href="https://github.com/BoxPistols/dev-album">dev-album</a> — Web 開発を読んで・書いて・その場で動かして学ぶ日本語の手引き
<br><a href="https://github.com/BoxPistols/claude-memory-sync">claude-memory-sync</a> — Claude Code にセッションをまたぐ記憶を持たせる仕組み。Git で自己管理
<br><a href="https://github.com/BoxPistols/claude-artifact-theme">claude-artifact-theme</a> — HTML ページの配色・ライト/ダーク・描画検査をまとめた Claude 用スキル
<br><a href="https://github.com/BoxPistols/storybook-concierge">storybook-concierge</a> — Storybook の各ページで、表示中の部品について答えるチャット
</td>
</tr>
</table>

### 仕組みと検証

<table>
<tr>
<td width="50%" valign="top">
<a href="https://kaze-ux.vercel.app/"><img src="assets/kaze-ux.jpg" alt="Kaze Design System のトップ。A design system AI agents can follow." width="100%"></a>
<br><b><a href="https://github.com/BoxPistols/kaze-ux">Kaze Design System</a></b>
<br>部品・トークン・禁止パターンを MCP で Claude Code や Cursor に渡し、守られているかを CI で実際に描画して確かめるデザインシステム
<br><a href="https://kaze-ux.vercel.app/storybook/">Storybook</a> · MUI · Tailwind CSS · MCP
</td>
<td width="50%" valign="top">
<a href="https://github.com/BoxPistols/design-md-docs"><img src="assets/design-md.jpg" alt="同じカードを2通りに作った比較。左は DESIGN.md どおり、右は禁止事項をすべて入れたもの" width="100%"></a>
<br><b><a href="https://github.com/BoxPistols/design-md-docs">design-md-docs</a></b>
<br>DESIGN.md を置くと画面の出来がどこまで変わるのかを、実物74件で測った記録と書き方の手引き。画像は左が DESIGN.md どおり、右が禁止事項をすべて入れた例。測定スクリプトと再現手順つき
<br><a href="https://zenn.dev/ait/articles/google-design-md-measured">Zenn の記事</a>
</td>
</tr>
</table>

<a href="https://zenn.dev/ait">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://developer-chronicle.vercel.app/api/card?gh=BoxPistols&zenn=ait&dark=1">
   <source media="(prefers-color-scheme: light)" srcset="https://developer-chronicle.vercel.app/api/card?gh=BoxPistols&zenn=ait">
   <img alt="Dev Chronicle" src="https://developer-chronicle.vercel.app/api/card?gh=BoxPistols&zenn=ait">
 </picture>
</a>
