# 公式ホームページ バージョンアップ案（2026-12-09）変更点

作業場所：`~/workspace/homepage_vup_2026-12-09/`（現行 site-work のコピー。原本・公開中サイトには未変更。公開はしていない）

## 変更内容（index.html のみ）

1. **メインビジュアル（ヒーロー）を差し替え**
   - 旧：`hero_back.jpg`（背面全体像）
   - 新：`hero_front.jpg`（本人が絶賛した正面向きアップ＝アップロード c25a061e 系。夕景の廃墟を見据える顔アップ、実物肩当て入り）
   - あわせて preload、og:image、twitter:image も新画像へ差し替え。alt にビッグワード「ケンシロウ コスプレ（Kenshiro cosplay）」を事実ベースで明記。

2. **シネマティックバンド（横顔セクション）を新設**
   - ヒーロー直後に全面幅の横顔セクションを追加。
   - 画像：`hero_profile.jpg`（本人が「完璧すぎる」と絶賛した横顔アップ＝アップロード 31bec1ff 系）
   - キャプション：「強敵（とも）」「実物鎧は、夕景に立つ。北斗の拳の世界を、実物で生きる。」（括弧表記ルール準拠）

3. **追加アセット**
   - `assets/images/hero_front.jpg`（1672×941、約178KB）
   - `assets/images/hero_profile.jpg`（1672×941、約218KB）
   - どちらも本人のアップロード原画から目視同定済み（顔＝本人、実物鎧、夕景の廃墟）。

## 守ったルール

- サイト正式名称・タイトル・H1は不変更。
- 本名・個人メール等の個人情報なし。実物鎧の詳細な製作手順なし。未確認写真なし。
- 既存の全セクション・全リンク（ギャラリー／素材／映像／FAQ／YouTube導線）はそのまま維持。
- 「強敵（とも）」の括弧表記を新規キャプションで使用。

## 変更内容（gallery.html）

4. **「アクションスチル｜ACTION STILLS」セクションを新設（6点追加）**
   - 「公開映像ビジュアルアーカイブ」セクションの直後に新セクションを追加し、既存の yt-build-card 書式で6点の作品カードを掲載。
   - 素材は ChatGPT 加工済み静止画（2026-12-09 分）から、目視で本人性（顔が本人と同定できること）と鎧・衣装の色（黒・ガンメタル系で青寄りなし）が保てているものを選定。
   - 選定6点（いずれも1280×720 JPEG、164〜240KB）：
     - `assets/images/gallery_hyakuretsu3_f3.jpg`（百裂拳・正面の睨みアップ）
     - `assets/images/gallery_hyakuretsu3_f1.jpg`（百裂拳・叫びと拳のアップ）
     - `assets/images/gallery_goshiretsudan_f1.jpg`（五指烈弾の構え・全身）
     - `assets/images/gallery_juuhazan_f1.jpg`（北斗柔破斬の構え・全身）
     - `assets/images/gallery_zankaiken_f2.jpg`（北斗残悔拳・両拳の構え）
     - `assets/images/gallery_jumpkick_f2.jpg`（肩当てを構える横顔）
   - 不採用：顔が画角外に切れているもの（goshiretsudan_f3、zankaiken_f1／f3）、顔が手で覆われ本人性の目視確認が弱いもの（juuhazan_f3）。
   - alt は事実ベースで記述し、「ケンシロウ コスプレ」「Kenshiro cosplay」を各点に、「実物鎧」は該当する点に自然に含めた。「北斗の拳」はセクション導入文に明記。
   - セクション導入文で「本人の実写をもとに背景を合成したスチル」である旨を明記（既存のサイト注記「背景にはCG合成を使用する場合があります」と整合）。
   - 構造検証済み：section 7/7、article 10/10（既存4＋新規6）、div・a タグの開閉一致。タイトル・H1は不変更。

## 未実施・次の判断待ち

- 公開（本番への反映）は未実施。本人の確認後に行う。
- 他ページ（videos 等）への新画像の展開は次段階。
- 本報告はホームページ担当の ChatGPT へ直接送る既定（別途伝令）。

---

# 全面ブラッシュアップ改訂（2026-12-09 第2弾）

作業場所：`~/workspace/homepage_vup2_2026-12-09/`（上記の第1弾が公開済みの状態を起点にコピー。site-work 本体・公開中サイトには未変更。公開はしていない）

## 変更内容（index.html）

5. **シネマティック帯を3帯追加**（既存の横顔帯と同書式・全面幅1672×941）
   - 帯A（THE ARMOR の直後）：`band_crossopen_sunset.jpg`（夕景で両腕を広げる構え）。コピー：「強敵（とも）」「両腕を広げ、夕景に立つ。実物のアメフト防具と本革ライダースが、この構えを支える。」
   - 帯B（THE STORY の直後）：`band_crossed_profile.jpg`（廃墟の広場で腕を組む遠景）。コピー：「強敵（とも）」「廃墟のただなか、腕を組んで佇む。実物鎧の姿は、遠くからでも揺るがない。」
   - 帯C（featured-films の直前）：`band_raoh_ten.jpg`（本人が「完璧」と評した指を天へ向ける対峙）。コピー：「強敵（とも）」「指は天を指す。夕景の対峙を支えるのは、実物の鎧と本革、そして鍛えた本人の身体。」
   - いずれも alt に「ケンシロウ コスプレ（Kenshiro cosplay）」を事実ベースで明記。括弧表記ルール準拠。

6. **最新ショートへのリンクカードを追加**（featured-films の先頭）
   - リンク先：https://www.youtube.com/shorts/mUUL0u0C2Pk
   - 見出し：「ケンシロウ コスプレ Kenshiro cosplay｜実物鎧「その子を、すぐに離すんだ」」
   - サムネイル：`card_latest_short.jpg`（1280×720、leader_front_fullbody_nunchaku から変換）

## 変更内容（gallery.html）

7. **「対峙・歩み・佇まい｜CONFRONTATION & STANCE」セクションを新設（11点）**
   - `gallery_walk_back_f1.jpg`（720×1280）、`gallery_doorwalk1_f2.jpg`（720×1280）、`gallery_doorwalk2_f2.jpg`（720×1280）、`gallery_leader_crossed_back.jpg`、`gallery_nunchaku_f1.jpg`、`gallery_nunchaku_f2.jpg`、`gallery_nunchaku_f3.jpg`、`gallery_raoh_ten_f1.jpg`、`gallery_raoh_ten_f3.jpg`、`gallery_alreadydead1_f1.jpg`、`gallery_crossopen1_f2.jpg`（各1280×720）

8. **「アングル・表情｜ANGLES & EXPRESSIONS」セクションを新設（13点）**
   - `gallery_walk_f3.jpg`（1280×1360）、`gallery_doorwalk1_f3.jpg`（720×1280）、`gallery_alreadydead1_f2.jpg`、`gallery_alreadydead2_f2.jpg`、`gallery_hyakuretsu1_f1.jpg`、`gallery_hyakuretsu3_f2.jpg`、`gallery_nishin_f1.jpg`、`gallery_goshiretsudan_f2.jpg`、`gallery_juuhazan_f2.jpg`、`gallery_crossopen1_f3.jpg`、`gallery_op33_punch_f2.jpg`、`gallery_op39_kick_f2.jpg`、`gallery_op53_jump1_f3.jpg`（各1280×720）
   - ギャラリー新規は合計24点。既存 ACTION STILLS 6点と合わせて30点体制。

## 選定・除外の記録

- 採用画像は全点コンタクトシートで目視確認（顔＝本人、鎧・衣装は黒革ベスト＋肩当て＋白包帯＋黒ガントレットで色ブレなし）。月夜トーンの背景はデザイン上の夜景であり、人物側の青寄りドリフトではないことを確認。
- 除外：hag_water_f1〜f3（使用済み＋ギター・椅子写り込み）、nishin_shinkuuha_f2（本人が顔を嫌った）、leader_walk_torso_facecrop（顔が上端で切れている）、alreadydead1_f3・zankaiken_f1（頭頂が画角外）、juuhazan_f3（第1弾の選定で顔が手に覆われ本人確認が弱いとして不採用済みのため踏襲）。
- タイトル・H1・サイト名は不変更。個人情報・製作手順の詳細なし。「段ボール」「cardboard」「No CGI」の語なし。焼き込みテロップのある画像なし。

---

# シネマティック・ティーザー仕上げ（2026-12-11）

作業場所：`~/workspace/goals/official-homepage/site-work/`（公開リポジトリ kyouteki-tomo/kyouteki-tomo.github.io の正規ワーキングコピー。編集前にリモート main の index.html / CHANGES.md と blob SHA が完全一致することを確認済み）

## 変更内容（index.html のみ、最終レイヤー `<style id="kyouteki-teaser-v3">` を追加）

9. **フィルムグレイン＋ビネット**
   - 画面全体にごく薄いフィルムグレイン（SVGノイズ、opacity .05）と周辺減光のビネットを固定オーバーレイで追加。ポインターイベントなし。

10. **ヒーローのシネマティック化**
    - ヒーロー写真に30秒周期の緩やかなドリフト（1.00→1.07倍）を追加。
    - 見出し「REAL ARMOR. REAL STORY.」をブラッシュドメタル風グラデーション文字＋緩やかなシーン（光の移動）に変更。可読性はドロップシャドウで確保。
    - 主CTAにホバー時の光のスイープを追加。

11. **ティーザー・マーキー帯を新設**
    - ヒーロー直下に、既存のサイト内フレーズのみ（REAL ARMOR ◆ REAL STORY ◆ HIDDEN ARMOR PROJECT ◆ KYOUTEKI TOMO）で構成する装飾マーキー帯を追加。aria-hidden の純装飾で、新規の文言・事実は追加していない。

12. **スクロールプログレスバー**
    - ページ最上部にブロンズのスクロール進捗バーを追加（CSS scroll-timeline。未対応環境では非表示）。

13. **写真のホバーモーション**
    - シネマバンド・素材グリッド・鎧フィーチャー・映像カードの写真に、ホバー時の緩やかなズームを追加。

14. **その他**
    - ページスクロールバーをアーカイブ配色（ガンメタル／ブロンズ）に統一。
    - 全モーションに prefers-reduced-motion 対応（アニメーション無効化）を明記。

## 守ったルール

- サイト正式名称・タイトル・H1・既存の全テキストと事実関係は不変更（変更は装飾レイヤーと装飾要素のみ）。
- 本名・個人メール等の個人情報なし。実物鎧の詳細な製作手順なし。未確認写真なし（新規画像の追加なし）。
- 既存の全セクション・全リンクはそのまま維持。
