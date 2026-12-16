# HoK 国際版ロスター・検証台帳

最終照合日: 2026-12-17（日本時間）／対象: `hok/index.html`。これは **完成報告ではない**。

## ロスターの扱い

- 収録: **120件の候補エントリ**。英語名の完全一致重複: 0件。
- 「Flowborn」は Assassin / Mage / Marksman / Roamer / Tank の5種類を別エントリとして扱っている。**120件 = 固有キャラクター120人ではない**。この5件を1人として数える場合は116人相当（ただし個々のモード実装と地域差は別途検証）。
- 外部DB [Honor of Kings Hub](https://hub-game.com/hok/en/heroes) は2026-12-04時点のゲーム内Camp統計を出典とし、120件相当の名簿を掲示。
- 別の非公式資料 [METAMMO](https://metammo.com/honor-of-kings-guide/heroes) は2026-11-01時点で**113人**と記載。試用中のArena of Valor勢やFlowbornの数え方が異なる可能性があり、現段階では差異が未解消。
- [Level Infinite公式プレス（2026-06-17）](https://press.levelinfinite.com/en/HONOR-OF-KINGS-ROLLING-OUT-THE-MOST-COMPREHENSIVE-UPDATE-OF-2026-HOK-P) はDevaraおよびAoV出身3ヒーロー追加を告知。**期間限定試用か常時選択可能か**はヒーローごとに継続確認する。
- [公式ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html) は動的表示で、取得できる静的テキストから総数を確定できない。**国際版公式総数は未検証**。120を公式の確定総数と表示しない。

## 検証の基準

1. 「候補」= 名簿への掲載のみ。スキルやレーンは未確認。
2. 「技概要を資料照合」= スキル名・基本効果を個別の外部資料で確認。ただし実機・最新パッチの完全照合は未了。
3. 「技レベル別数値を資料照合」= 一つ以上の資料からCD・倍率・レベル別数値を転記し、出典・観測日を登録。実機を確認しない限り「公式実機検証済み」とは呼ばない。
4. 「完全検証」= 最新国際版パッチで全スキル・数値・5レーン適性・ビルド・アルカナ・スペル・相性・具体的な対策・動画URLが確認され、公開ページでも動作確認済み。動画は確認済み実URLのみ登録。
5. 信頼できる資料がない場合は必ず「未検証」。推測で数値や勝率を書かない。

## 2026-12-17：関羽・花木蘭の攻略追加／12月11日Camp転載確認

- **関羽（Guan Yu、ID51）**：[HoK Hub](https://hub-game.com/hok/en/heroes/guan-yu)・[Scrim Lab英語](https://hok-scrim-lab.com/heroes/guan-yu)・[日本語](https://hok-scrim-lab.com/ja/heroes/guan-yu)を12/17閲覧。通常・突撃形態の全技能、S1 CD6.5〜5秒・通常基礎500〜1900、ULT CD60/50/40秒と突撃距離75%短縮、1/22調整を記録。S1突撃押し出し基礎はHubおよびScrim Lab日本語360、英語履歴380の差があり、Hub表を暫定と明記。S2全Lv別CD、パッシブ中間Lv・会心適用範囲は未確認。[非公式旧版動画](https://www.youtube.com/watch?v=Os9rk-WXP-M)（2025-08-07）を登録。
- **花木蘭（Mulan、ID87）**：[HoK Hub](https://hub-game.com/hok/en/heroes/mulan)・[9/10調整](https://hub-game.com/hok/en/patches/2026-09-10)・[Scrim Lab](https://hok-scrim-lab.com/heroes/mulan)・[HoKStats](https://hokstats.gg/heroes/mulan/)を12/17閲覧。軽剣・重剣の全技能概要を分け、5刻印での回復80〜160＋追加HP1%、非ヒーロー起爆のダメージ・回復半減、両形態S1 CD7.5〜6秒、重剣技能中45%軽減とCC無効を記録。重剣S1/S2の基礎値は2024-08-08/2025-08-14調整の明示増分から算出。重剣→軽剣ULTの係数・攻速・持続、S2/ULTの全Lv別CDと中間Hero Lvは未確認。[非公式動画](https://www.youtube.com/watch?v=37Uxq5x3wQQ)（2026-06-03）は中国版由来の可能性があり現行国際版の解説として保証しない。両者の公式個別動画は未確認。
- **統計・装備**：[HoKStatsのCamp転載](https://hokstats.gg/official-popularity/)が12/11取得・120件に更新（12/12確認表記）。関羽47.3/0.4/0.2%、花木蘭50.9/0.4/0.0%（勝率/使用率/BAN率、丸め表示）。HoK Hubは12/04のまま。各2構成の装備・アルカナ・スペルは8/28参考、現在の最適性は未検証。その他の118件の旧統計は未更新。Clash以外の4レーン・対面別勝率・動画本編未検証。
- **ロスター**：[HoK Hub一覧](https://hub-game.com/hok/en/heroes)の120名称を実データと空白・大小文字正規化比較、欠落・余剰・ID/名称重複0。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行、[公式Camp](https://camp.honorofkings.com/h5/hero-hot-list/index.html?lang_type=en)も静的本文を取得できず、常設実装総数・試用区分は未確定。[公式ニュース](https://www.honorofkings.com/global-en/news-list.html?sid=0)は12/04テストサーバーと12/03本番の告知を掲載、[HoKStats調整](https://hokstats.gg/patch-notes/)最新掲載12/03。
- **進捗**：候補120、参考レーン120、技能概要74（+2）、部分以上の数値表68（+2）、個別動画リンク登録キャラ44（+2、公式・非公式混在）、完全検証0。概要残46、数値表残52。
- **保存・検査**：[3729493](https://github.com/zmew/kyavet-site/commit/372949372fb9f513efda3833970df46e6e146fdb)の指定再取得でblob SHA 3cf70a23b91536c1431ab42a91c10c01bfc4749d 一致。JSON解析・全数値表列整合・ID/名称一意性正常。前回版と比較して変更キャラ2件、日付以外のHTML/CSS/JS同一。変更ファイルhok/index.htmlのみ。実ブラウザ・スマホ操作は未検証。MLBB変更なし。
- **公開**：[前回最終Pages](https://github.com/zmew/kyavet-site/actions/runs/49677745221)のbuild/report-build-status/deploy成功を確認。独自ドメイン https://kyavet.com/hok/ は直接取得失敗。今回のActions状態は別途確認。

## 2026-12-16：夏侯惇・項羽の攻略追加

- **夏侯惇（Dun、ID32）**：[HoK Hub](https://hub-game.com/hok/en/heroes/xiahou-dun)、[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/dun)、[10/21パッチ](https://hub-game.com/hok/en/patches/2026-10-21)を12/16閲覧。全技能・掲載Lv別CD・基礎値、S1再発動の打ち上げ、S2確定ダメージとULT短縮、ULTのCC無効、低HP回復を記録。10/21弱体化後のS1基礎350〜700、ULT360〜720を反映。パッシブ中間Hero Lv値・複数対象回復判定は未検証。[公式チャンネル掲載のクリエイター制作コンボ動画](https://www.youtube.com/watch?v=BQuzLnBqMJ0)（2025-04-02）は旧版・本編未照合。
- **項羽（Xiang Yu、ID106）**：[HoK Hub](https://hub-game.com/hok/en/heroes/xiang-yu)、[Scrim Lab](https://hok-scrim-lab.com/heroes/xiang-yu)を12/16閲覧。全技能、S2敵与ダメ30%低下、ULT不死とCC無効、2025-06-24の縦斬り基礎250＋50/Lvおよび横斬り回復350＋70/Lvを登録。パッシブの発動間隔はHoK Hub本文90秒、Scrim Lab概要表示1秒のため表示種別を注記。ULT補正計算順序と回復判定は未実測。公式技能解説は未確認につき[非公式実戦動画](https://www.youtube.com/watch?v=abnsxbhIJI8)（2026-06-06）のみ登録。
- **統計・構成**：Camp 2026-12-04転載（勝率/使用率/BAN率）：夏侯惇51.73/1.50/0.58%、項羽50.66/1.15/0.07%。各2構成の装備・アルカナ・スペルは2026-08-28取得の参考。Clash主要分類・Roam候補以外の適性、対面別勝率、最新構成、動画本編は未検証。
- **ロスター**：[HoK Hub英語一覧](https://hub-game.com/hok/en/heroes)から120名称を抽出して実データと大小文字・空白を正規化して比較。欠落・余剰・ID/英語名重複0。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行のみで公式実装総数未確定。[HoKStats本番履歴](https://hokstats.gg/patch-notes/)の最新確認日は12/03、今回の2体は対象外。公式ニュース一覧の静的本文は取得できず、これ以降の本番更新なしとは断定しない。
- **進捗**：候補120、参考レーン120、技能概要72（+2）、部分以上の数値表66（+2）、個別動画登録キャラ42（+2）、完全検証0。概要残48、数値表残54。
- **保存・検査**：[c71bbe8](https://github.com/zmew/kyavet-site/commit/c71bbe89e68cb2f87d3b3e593b5427f1438ad5b0)を指定再取得、blob SHA 76c5202954672bfb036574917b28476cc86affa4。JSON解析、数値表列整合、既存118件保持を確認。日付以外のHTML/CSS/JSは前回と一致。旧MLBB変更なし。実ブラウザ・スマホ操作は未検証。
- **公開**：独自ドメイン https://kyavet.com/hok/ はWeb直接取得失敗。前回最終コミットのActions照会結果：取得結果なし。今回のPages状態は別途照会。

## 2026-12-15：扁鵲・ルアンナの攻略追加／刷新前後の資料分離

- **扁鵲（Dr Bian、ID31）**：[11/17公式告知転載](https://wiki.bittopup.com/de/hok/news/4b6a7aa4a8b1ea4d93ab9a8ad159d17670f76f)、[HoK Hub調整](https://hub-game.com/hok/en/patches/2026-11-17)、[Scrim Lab](https://hok-scrim-lab.com/heroes/dr-bian)を12/15閲覧。味方蘇生CD60秒、S1着地爆発170〜340・毎秒毒60〜120、S2刷新（打ち上げ・毒だまり通過で最大2回強化、旧回復削除）とCD10〜8秒、ULT処刑・CD20/18/16秒を登録。公式告知で明記された増分からLv表を算出。自己追加回復は告知15%追加HPと12/07日本語実機表示0.15%（HoK Hubの報告）が矛盾するため未確定。S1補充8.5〜7秒の中間値、全Lv発動CD・蘇生条件・ULT回復量などは未検証。[公式刷新解説](https://www.youtube.com/watch?v=AKwcFpnEPBU)（11/14公開）を登録。個別ページの旧技能本文は11/17未更新と明示されているため現行仕様に転用しない。
- **ルアンナ（Luara、ID75）**：[HoK Hub](https://hub-game.com/hok/en/heroes/luara)、[Scrim Lab](https://hok-scrim-lab.com/heroes/luara)と11/17告知を照合。パッシブ・全3技能、S1の壁越え・刀による索敵、S2 CD8〜6.5秒、ULT CD50/45/40秒・盲目1.5秒を登録。11/17弱体化後のS1基礎30〜60＋物攻14%、S2基礎400〜800＋追加物攻130%、9/23の基本会心ダメージ185%を採用。S1移速減衰時間、S2のCD返還率、刀のCD短縮の資料差は保留。[公式技能紹介](https://www.youtube.com/watch?v=-HTUevvN1ks)（2024-06-19）は2026年8月刷新前の旧版。
- **統計・装備**：英語版Camp 12/04転載は扁鵲51.92/1.57/1.25%、ルアンナ49.70/0.96/0.09%（勝率/使用率/BAN率）。各2構成の参考装備・アルカナ・スペルは8/28取得分。現行最適性、対面別勝率、他4レーン、動画本編と現行仕様の一致は未検証。
- **ロスター**：[HoK Hub英語一覧](https://hub-game.com/hok/en/heroes)の120名称を取得し、大小文字・空白を正規化して実データと比較：欠落・余剰・ID/名称重複0。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行のみで公式常設総数未確定。[公式ニュース一覧](https://www.honorofkings.com/global-en/news-list.html?sid=0)は12/04のテストサーバー告知と12/03本番更新を区別。確認した最新の[本番調整履歴](https://hokstats.gg/patch-notes/)は12/03、今回2体は対象外。
- **進捗**：候補120、参考レーン120、技能概要70（+2）、部分以上の数値表64（+2）、個別動画登録キャラ40（+2）、完全検証0。概要残50、数値表残56。
- **保存・検査**：[0d06e93](https://github.com/zmew/kyavet-site/commit/0d06e93598b1c742cc3d7dd6712b44ea158113bf)の指定再取得で全文一致、blob SHA 6ffb363e7bd04ae39c100152743dba14d5093c91。JSON解析、全数値表の列整合性、既存118件保持を確認。トップの日付以外のHTML/CSS/JSを変更していない。旧MLBB変更なし。実ブラウザ・スマホ操作は未検証。
- **公開**：[前回最終Pages](https://github.com/zmew/kyavet-site/actions/runs/49176939763)のbuild/deploy/report-build-status全成功を確認。独自ドメイン https://kyavet.com/hok/ は直接Web取得不可。今回の公開状態は別途照会。

## 2026-12-14：宮本武蔵・ナコルルの攻略追加

- **宮本武蔵（Musashi、ID88）**：[HoK Hub](https://hub-game.com/hok/en/heroes/musashi-miyamoto)、[Scrim Lab](https://hok-scrim-lab.com/heroes/musashi)を12/14閲覧。パッシブ、S1/S2/ULT、掲載全Lv別CD・基礎値、S1飛翔物撃墜・CC無効、S2命中時CD50%短縮、ULTの回復5秒遅延を登録。2025-11-27のS1強化、2025-05-01のCD・シールド調整に整合。パッシブ倍率の物攻／追加物攻表記差と旧パッチの基礎値との差を注記し未確定扱い。[公式応用動画](https://www.youtube.com/watch?v=cx_4Yh118n8)（2024-08-14）説明欄の無敵表記は現行資料のCC無効と区別。
- **ナコルル（Nakoruru、ID89）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/nakoruru)・[日本語](https://hub-game.com/hok/ja/heroes/nakoruru)・[Scrim Lab](https://hok-scrim-lab.com/heroes/nakoruru)を12/14閲覧。2026-11-05のS1基礎400〜800、ULT基礎700/1050/1400への強化と2026-05-14パッシブ強化を照合。2025-06-24の刷新後の地形越え・最大3スタック・対非ヒーロー回復を反映。S1割合補正の英文は対象が曖昧なため保留。[公式インドネシア基礎動画](https://www.youtube.com/watch?v=o6FTr91BPjg)（2024-09-26）は刷新前のため旧版と明記。
- **統計・装備**：Camp 2026-12-04外部転載の勝率/出現率/BAN率は宮本武蔵48.98/0.80/0.27%、ナコルル50.87/0.57/0.14%。各2構成、アルカナ・スペルは2026-08-28のPopular取得分。定性相性・コンボは実機・対面別勝率未確認。動画本編未照合。
- **ロスター**：[HoK Hub英語一覧](https://hub-game.com/hok/en/heroes)（12/14閲覧）の120名称を実データと比較し、空白・大小文字正規化で欠落・余剰0、ID一意120。別資料[HoKStats](https://hokstats.gg/heroes/)も120件を掲示。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行のみで公式人数・試用の現状は未確定。[最新掲載パッチ](https://hub-game.com/hok/en/patches)は12/03で両者対象外。
- **進捗**：候補120、参考レーン120、技能概要68（+2）、部分以上の数値表62（+2）、個別動画登録キャラ38（+2）、完全検証0。概要残52、数値表残58。
- **保存・検査**：[d5cdf40](https://github.com/zmew/kyavet-site/commit/d5cdf40f10cc5c5d298e60b565602ed525718987)から全文再取得し保存内容と完全一致、blob SHA 5ad19d93993d634b3420fb04e7b78f59c8fc9abf。JSON解析・数値表列整合性・既存118件保持を確認。トップの日付以外のHTML/CSS/JSは変更せず、MLBB変更なし。ブラウザ実行・スマホ操作未検証。
- **公開**：独自ドメイン https://kyavet.com/hok/ の直接Web取得失敗。前回最終・今回攻略コミットのpushイベントActions検索は空配列で公開成功とは扱わない。別途一覧で取得できたrunの状態は報告に記載。

## 2026-12-13：アレン・白起の攻略追加／公式動画の対象確認

- **アレン（Allain、ID3）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/allain)・[日本語](https://hub-game.com/hok/ja/heroes/allain)・[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/allain)・[HoKStats](https://hokstats.gg/heroes/allain/)を12/13閲覧。全4技能、S1 CD5〜4秒、4/29調整後の基礎110〜220＋物攻38%、S2の表示2秒／補充10秒・2チャージ、ULT CD45/40/35秒・シールド450/675/900を登録。3刻印時のCC無効・混合/確定ダメージを区別。パッシブ中間Hero Lv、S2全Lv別CD、連撃合計・実機は未確認。[公式プロ解説](https://www.youtube.com/watch?v=uwjfSylRAoc)（2025-09-08）を登録。別のLATAM動画は題名Allain・説明欄Umbrosaと不一致のため登録しない。
- **白起（Bai Qi、ID13）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/bai-qi)・[日本語](https://hub-game.com/hok/ja/heroes/bai-qi)・[Scrim Lab](https://hok-scrim-lab.com/heroes/bai-qi)を12/13閲覧。[2/05公式更新告知の転載](https://wiki.bittopup.com/hok/news/18e6c780af0a4a44daaa48ea767fdac1faef)と照合し、S1の基礎ダメージ180〜400・基礎回復90〜180（明示された増分で算出）を登録。S2 CD12〜9秒、ULT CD40/35/30秒・挑発基礎1/1.2/1.5秒、追加HP1000あたり0.2秒、上限2.5秒。S1の全Lv別CD、回復補正順は未確認。[公式基礎](https://www.youtube.com/watch?v=WOpOLJ82ZHU)（2025-04-28）・[公式応用](https://www.youtube.com/watch?v=LaxIMAWfOhA)（2025-05-07）を登録。応用動画の説明欄からULTとS1チャージの同時操作を確認、現行実機未確認。
- **統計・装備**：Camp 12/04外部転載の勝率/出現率/BAN率はアレン50.00/0.42/0.03%、白起52.25/0.38/0.04%。各2構成、アルカナ、スペルは8/28 Popular取得分であり最新最適性を保証しない。Clash以外の適性、有利対面・対面勝率は未照合。動画本編と現行仕様の一致も未確認。
- **ロスター**：[HoKStats一覧](https://hokstats.gg/heroes/)の12/13閲覧120名称を実データと全件比較（空白・大小文字正規化）し、欠落・余剰0。ID・英語名重複0。[HoK Hub一覧](https://hub-game.com/hok/ja/heroes)も120件。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行で全名簿取得不可。公式常設人数・試用の現状は未確定。[最新掲載パッチ](https://hub-game.com/hok/en/patches)は12/03で今回の2体は対象外。
- **進捗**：候補120、参考レーン120、技能概要66（+2）、部分以上の数値表60（+2）、個別動画登録キャラ36（+2）、完全検証0。概要残54、数値表残60。
- **保存・検査**：[6a72b9e](https://github.com/zmew/kyavet-site/commit/6a72b9ef4a9f51bbce33aa03223d966fa29cc319)の指定再取得で返却blob SHA一致。JSON解析、数値表の列整合性、ID・名称一意性正常。旧コミットとの比較でキャラ変更は2件のみ、トップの日付以外のHTML/CSS/JS一致。変更ファイルはhok/index.htmlのみ。実ブラウザ・スマホ操作は未確認。MLBB変更なし。
- **公開**：独自ドメインへの直接Web取得失敗。前回最終コミットと今回攻略コミットのpushイベントのActions照会は空配列。デプロイ成功を確認できていない。

## 2026-12-12：公孫離・虞美人の攻略追加／反撃と回避の比較

- **公孫離（Arli、ID8）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/gongsun-li)・[日本語](https://hub-game.com/hok/ja/heroes/gongsun-li)・[HoKStats](https://hokstats.gg/heroes/arli/)を12/12閲覧。パッシブの基礎230〜460＋追加物攻55%（11/05強化後）、4秒の傘再発動、S1 CD7.5〜6秒、S2 CD11〜10秒・1回基礎300〜600、ULT CD25/20/15秒・基礎400/600/800を登録。飛翔物の個別撃墜可否・中間Hero Lv・再発動CD処理は未確認。[非公式解説](https://www.youtube.com/watch?v=zBNrYkqnIyE)（2023-12-14）を旧版参考として登録。公式技能解説は未確認。
- **虞美人（Consort Yu、ID21）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/consort-yu)・[日本語](https://hub-game.com/hok/ja/heroes/consort-yu)・[Scrim Lab](https://hok-scrim-lab.com/heroes/consort-yu)・[HoKStats](https://hokstats.gg/heroes/consort-yu/)を12/12閲覧。パッシブ90〜180＋物攻12%（2026-01-22調整後）、S1 CD6.5〜5秒、S2 CD12.5〜10秒・物理攻撃無効2秒、ULT CD25/22.5/20秒・矢の段階減衰を登録。ULT着地後攻撃速度は資料本文20%と表12.5/15/17.5%が不一致のため保留。S2の発動時・習得時の攻撃速度増加の区別も実機未確認。[公式人物紹介](https://www.youtube.com/watch?v=qckfA4TNbl0)（2022-09-16）と[非公式実戦](https://www.youtube.com/watch?v=qnEdmAZ4xAY)（2026-06-07）を区別して登録。
- **統計・装備**：Camp 12/04外部転載の勝率/使用率/BAN率は公孫離46.93/0.68/0.15%、虞美人50.72/1.51/0.21%。参考装備・アルカナ・スペルは8/28取得分。相性とコンボは定性評価、Farm以外の適性と対面勝率は未検証。
- **ロスター**：[HoK Hub英語一覧](https://hub-game.com/hok/en/heroes)（12/12閲覧）120名称を実データと全件比較、Flowborn括弧前空白を正規化して欠落・余剰0。ID・英語名重複0。[HoKStats一覧](https://hokstats.gg/heroes/)も120件。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)の静的表示からは全名簿取得不可。常設公式総数は未確定。確認できた最新の[国際版調整](https://hub-game.com/hok/en/patches)は12/03、今回2体は対象外。
- **進捗**：候補120、参考レーン120、技能概要64（+2）、部分以上の数値表58（+2）、個別動画登録キャラ34（+2）、完全検証0。概要残56、数値表残62。
- **保存・検査**：[64f4f26](https://github.com/zmew/kyavet-site/commit/64f4f2661825a540f7d9484ff17e49e0b9821b59)指定再取得で全文一致。JSON解析、ID・名称一意性、全数値表の列数正常。変更は対象2件とトップの日付のみ。CSS・折りたたみ処理維持。実ブラウザ・スマホ操作未確認。MLBB変更なし。
- **公開**：独自ドメインの直接Web取得失敗。前回最終デプロイ照会：completed／success。今回の攻略コミットのActionsは照会時点で取得できず。公開画面の確認は未完了。

## 2026-12-11：啓・瑶の攻略追加／トップの資料日更新

- **啓（Sakeer、ID93）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/sakeer)・[日本語](https://hub-game.com/hok/ja/heroes/sakeer)・[Scrim Lab](https://hok-scrim-lab.com/heroes/sakeer)を12/11閲覧。蛍火の回復基礎50〜100（2026-08-13調整後、Hero Lv端点）、S1 CD10〜8秒・打ち上げ1秒、S2補充12〜9.5秒・最大3チャージ、ULT CD25/22.5/20秒・特殊茂み9/12/15秒を登録。発動間隔表示0.2秒と補充を区別。公式[Basic](https://www.youtube.com/watch?v=iyHIorEyRlw)（2025-02-06）・[Advanced](https://www.youtube.com/watch?v=nH3ZKu9Lcu0)（2025-02-10）を確認し、後者の説明欄にあるS2中S1の操作を掲載。蛍火の中間Hero Lv、自己回復間隔、映像本編の現行仕様は未検証。
- **瑶（Yaria、ID112）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/yaria)・[日本語](https://hub-game.com/hok/ja/heroes/yaria)・[Scrim Lab](https://hok-scrim-lab.com/heroes/yaria)・[Liquipedia](https://liquipedia.net/honorofkings/Yaria)を12/11閲覧。鹿形態・味方付着を通常技能と区別。パッシブCD60〜48秒、S1 CD10〜8秒、S2 CD12〜10秒、ULT基礎盾1000/1500/2000＋魔攻60%＋対象追加HP8%を登録（2024-12-12変更後）。自発離脱でULT CD50%短縮。ULTの表示CD15秒のみ確認、全Lv別CDと鹿の中間Hero Lvは未確認。[公式Moment of Glory](https://www.youtube.com/watch?v=f9byEmVhlKc)（2024-10-05）を人物／技能紹介として登録し、全技能解説とは区別。
- **統計・装備**：Camp 12/04外部転載の勝率/使用率/BAN率は啓52.85/0.41/0.02%、瑶49.33/1.11/1.58%。各2構成・アルカナ・スペルは8/28 Popularタブ取得分であり現環境の最適性未検証。相性は技能に基づく定性評価、Roam以外の4レーンと対面勝率は未検証。
- **ロスター**：[HoK Hub英語一覧](https://hub-game.com/hok/en/heroes)の12/11閲覧120名称をFlowbornの括弧前空白正規化のうえ実データと全件比較、欠落/余剰/ID・英語名重複0。[Scrim Lab](https://hok-scrim-lab.com/heroes)も12/10同期の120件。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行のみで公式常設総数未確定。[HoKStats調整履歴](https://hokstats.gg/patch-notes/)最新掲載12/03、今回2体は対象外。
- **進捗**：候補120、参考レーン120、技能概要62（+2）、部分以上の数値表56（+2）、個別動画登録キャラ32（+2）、完全検証0。概要残58、数値表残64。
- **保存・検査**：[a69bd3b](https://github.com/zmew/kyavet-site/commit/a69bd3b10e97be9f73b2ccb2ff4ff86ba059f821)指定再取得で全文一致。JSON解析、全数値表の列数、ID/名称一意性正常。変更は既存2件のデータとトップ制作日・ロスター再照合日・統計取得日の文言のみ。CSS・折りたたみ処理は変更なし。前回最終コミットからの差分はhok/index.htmlのみ。実ブラウザ・JS実行検査は未実施。MLBB変更なし。
- **公開**：[前回最終台帳のPages](https://github.com/zmew/kyavet-site/actions/runs/48429991823)のbuild/report/deploy全成功を確認。今回攻略のPages [run 48674179924](https://github.com/zmew/kyavet-site/actions/runs/48674179924) は照合時 in_progress。独自ドメインと代替GitHub Pages URLの直接Web取得は失敗。公開画面・スマホ実機未確認。

## 2026-12-10：ドリア・少司縁の攻略追加／技能リセットとゴールド管理

- **ドリア（Dolia、ID29）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/doria)・[日本語](https://hub-game.com/hok/ja/heroes/doria)・[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/dolia)を12/10閲覧。パッシブと全3技能、S1 CD12〜10秒・第1〜3波各135〜270・第4波270〜540（8/27強化後）、S2 CD12.5〜10秒・回復320〜640を登録。ULTは味方の残りCDが最長の技能をリセットする。表示CD0秒と実際のCD（基礎10/9/8秒＋対象技能に依存）を区別。補正の全段階・パッシブ中間Hero Lvは未確認。[公式解説](https://www.youtube.com/watch?v=3SjqWGhJcTQ)（2024-07-16公開）を登録。
- **少司縁（Dyadia、ID34）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/shao-siyuan)・[日本語](https://hub-game.com/hok/ja/heroes/shao-siyuan)・[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/dyadia)を12/10閲覧。パッシブ準備7.5〜6秒、S1/S2 CD12.5〜10秒、S2再発動の0.75秒スネア、ULT CD45/40/35秒・付与済みの敵への1秒スネア、ゴールドによる基礎回復・ダメージ増加を登録。Scrim Labのパッシブ表示1秒と準備時間は区別し、再発動時のCD処理・中間Hero Lvは実機未確認。[公式解説](https://www.youtube.com/watch?v=WlwNGuk9n1s)（2024-09-23公開）を登録。
- **統計・装備**：Campの12/04外部転載（ドリア47.12%/1.86%/0.77%、少司縁49.67%/1.11%/1.39%、順に勝率/使用率/BAN率）。参考ビルド各2構成・アルカナ・スペルは8/28取得。現環境での最適性は未検証。相性は技能ベースの定性評価、他4レーンは未検証。動画は認証チャンネル・公開日・説明確認のみ、本編現行照合未実施。
- **ロスター**：[HoK Hub英語一覧](https://hub-game.com/hok/en/heroes)の12/10閲覧120名称と実データを比較、欠落・余剰・ID/英語名重複0。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行のみで常設総数未確定。[HoKStats調整履歴](https://hokstats.gg/patch-notes/)の最新掲載12/03、今回2体は対象外。
- **進捗**：候補120、参考レーン120、技能概要60（+2）、部分以上の数値表54（+2）、個別動画30（+2）、完全検証0。概要残60、数値表残66。
- **保存・検査**：[6586cf2](https://github.com/zmew/kyavet-site/commit/6586cf234654b78ae84685d5003ec180c32d743e)指定で再取得しblob SHA一致。前回最終コミットとの比較で変更は2体のみ、JSON解析・全数値表列数・ID/名称一意性正常、JSON以外のHTML/CSS/JS完全一致。実ブラウザ・JS実行検査は未実施。MLBB変更なし。
- **公開**：[前回最終台帳](https://github.com/zmew/kyavet-site/actions/runs/48186196834)は成功、[今回攻略](https://github.com/zmew/kyavet-site/actions/runs/48429873807)は照合時進行中。独自ドメイン直接取得失敗、公開画面・スマホ実機未確認。

## 2026-12-09：明世隠・孫臏の攻略追加／統計取得日の差を明記

- **明世隠（Ming、ID85）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/ming-shiyin)、[日本語](https://hub-game.com/hok/ja/heroes/ming-shiyin)、[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/ming)を12/09閲覧。全4技能、S1/S2 CD5〜4秒、鎖の基礎30〜60、ULT CD40/35/30秒・基礎600/900/1200を登録。6/17調整のリンク直接命中時の効果増幅25%・4秒減衰を反映。S2の攻撃ステータス低下は資料差があり未確定。パッシブ中間Hero Lv、味方攻速全段階、実機の倍率計算は未確認。個別動画は未登録。
- **孫臏（Sun Bin、ID98）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/sun-bin)、[日本語](https://hub-game.com/hok/ja/heroes/sun-bin)、[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/sun-bin)を12/09閲覧。7/2調整後の固定移速、S2 CD12.5〜10秒・回復率25〜50%（Hub表）・CD短縮7.5〜15%、ULT CD45/40/35秒・沈黙1秒を登録。味方の回復適用条件、パッシブ中間Hero Lv、ULT減速倍率は未確認。[非公式S2解説](https://www.youtube.com/watch?v=ZF_fkCX6etI)（2026-07-11公開）はメタデータ確認のみ、公式動画と区別。中国版S46の変更は国際版実装未確認につき反映しない。
- **統計・装備**：外部一覧の英語版は12/04取得に更新されたが、個別ページは日付が揃っていない。孫臏は12/04（勝率49.99%、使用率0.31%、BAN率0.02%）、明世隠は11/27（49.2%、0.38%、0.02%）を採用し個別に日付記載。各2構成の参考装備・アルカナ・Healは8/28取得、最新最適性未検証。相性は定性的、他4レーン未検証。
- **ロスター**：[HoK Hub英語一覧](https://hub-game.com/hok/en/heroes)の12/09閲覧120名称と実データ比較（Flowbornの括弧前空白正規化）。欠落0、余剰0、英語名・ID重複0。公式[ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行のみで常設総数未確定。[HoKStats調整履歴](https://hokstats.gg/patch-notes/)の最新掲載12/03、今回の2体は対象外。
- **進捗**：候補120、参考レーン120、技能概要58（+2）、部分以上の数値表52（+2）、個別動画28（+1）、完全検証0。概要残62、数値表残68。
- **保存・検査**：[0e1b9fe](https://github.com/zmew/kyavet-site/commit/0e1b9fe9f61c29613a3e5d9a09530c23edf9c082)を再取得。初回の応答はタイムアウトしたがコミットとデータ保存を確認。前回コミットとの比較で変更は2体のみ、JSON解析・数値表列数・ID/英語名一意性正常、JSON以外のHTML/CSS/JSは完全一致。実ブラウザ・JS実行検査は未実施。MLBB変更なし。
- **公開**：[前回最終台帳](https://github.com/zmew/kyavet-site/actions/runs/47947397223)は成功、[今回攻略](https://github.com/zmew/kyavet-site/actions/runs/48186043094)は確認時進行中。独自ドメイン取得失敗、公開画面・スマホ実機未確認。

## 2026-12-08：張飛・蔡文姫の攻略追加／変身形態と回復の区別

- **張飛（ID116）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/zhang-fei)、[日本語](https://hub-game.com/hok/ja/heroes/zhang-fei)、[Scrim Lab](https://hok-scrim-lab.com/heroes/zhang-fei)を12/08照合。通常/変身S1・S2を区別。2026-04-29調整の変身技能基礎値・増分（S1 600+120/Lv、S2 480+96/Lv）、2024-07-25調整の中心打ち上げ0.5秒、11/17調整後の通常S2基礎盾700〜1400＋追加HP13%を登録。S2/ULT全Lv別CD、変身技能全CD、パッシブ中間Lvは未照合。[非公式技解説](https://www.youtube.com/watch?v=__0OcMbPyBQ)（2024-06-17）と[公式人物紹介](https://www.youtube.com/watch?v=79NVsIAb-KA)（2022-09-16）を別区分で登録。公式技解説として後者を扱わない。
- **蔡文姫（ID16）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/cai-wenji)、[日本語](https://hub-game.com/hok/ja/heroes/cai-wenji)、[Scrim Lab](https://hok-scrim-lab.com/heroes/cai-yan)を12/08照合。S1 CD15〜12秒、S2 CD10〜8秒・初撃スタン0.75秒、2回目の同一対象への跳弾ダメージ/スタンは初回の25%。ULT CD60/54/48秒（2026-07-30調整）、0.5秒ごとの回復基礎90/135/180、物理・魔法防御各200/300/400。[公式Advanced Tutorial](https://www.youtube.com/watch?v=nGvWWMYqRsQ)（2024-07-10）登録。回復対象決定タイミングや総回復実測、パッシブ中間Lvは未確認。
- **参考装備・統計**：各2構成、アルカナ、Healを登録（2026-08-28取得。最新最適性未検証）。11/27 HoK Camp転載の勝率/使用率/BAN率は張飛51.76/0.88/0.47%、蔡文姫51.71/1.45/1.92%。相性は定性的候補で対面勝率なし。主要レーンはRoam、他4レーン未検証。動画はメタデータを確認、本編現行一致未確認。
- **ロスター**：[HoK Hub一覧](https://hub-game.com/hok/en/heroes)の12/08掲載120名称を実データと比較（Flowborn空白正規化）：欠落0・余剰0・ID/英語名重複0。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)静的取得は5行で公式常設総数未確定。[HoKStats](https://hokstats.gg/patch-notes/)最新掲載12/03、今回2体は対象外。
- **進捗**：候補120、参考レーン120、技能概要56（+2）、部分以上の数値表50（+2）、個別動画27（+2）、完全検証0。概要残64、数値表残70。
- **保存・検査**：[64fa972](https://github.com/zmew/kyavet-site/commit/64fa9723cfaf129d3d2ea24c89260057c1144307)をコミット指定で再取得し全文一致。データ変更は2体のみ、CSS不変、JSON・全表の列数・一意性正常。実ブラウザ・JS実行検査は今回未実施。MLBB変更なし。
- **公開**：前回最終台帳のActions状況 []。今回攻略のActions状況（確認時） []。独自ドメインのWeb取得失敗、公開画面とスマホ実機未確認。

## 2026-12-07：黄忠・劉邦の詳細攻略／資料間の矛盾を明示

- **黄忠（Huang Zhong、ID57）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/huang-zhong)、[日本語](https://hub-game.com/hok/ja/heroes/huang-zhong)、[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/huang-zhong)を12/07閲覧。全4技能、S1 CD7.5〜6秒、S2 CD8〜6秒、S2基礎360〜720＋追加物攻80%（2025-12-16調整）、盾360〜720＋追加HP5.5%（2025-05-29調整）、ULT CD15〜12秒・防御各200/300/400・中心基礎350/525/700を登録。砲台中は対タワーダメージ50%低下。パッシブの持続時間は資料表示が異なる（1.5秒と1.1秒）ため現行実機で要確認。弾数中間値や倍率・射程距離は未照合。[公式ブラジル版解説](https://www.youtube.com/watch?v=_9541xD2wDc)（2024-02-25）を登録。
- **劉邦（Liu Bang、ID70）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/liu-bang)、[日本語](https://hub-game.com/hok/ja/heroes/liu-bang)、[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/liu-bang)を12/07閲覧。全4技能、2026-02-05パッシブ強化（基礎80〜160、遠距離294〜588）、2026-07-16 S1基礎650〜1300を登録。S1盾倍率はスキル本文が追加HP20%、パッチ履歴が魔攻90%と記載しているため**保留**。ULT通常詠唱2.2秒、0.4秒以降の早期転移、回復・S2最大チャージを区別。ULTのチャージ時間とスキルLvによる全数値の組み合わせは未照合。[公式国際版解説](https://www.youtube.com/watch?v=0UdFDEMrLHQ)（2024-09-03）を登録。
- **装備・相性・統計**：各2構成・アルカナ・スペルは2026-08-28の参考人気セット。劉邦は支援装備を含むためClashでの適否を未検証と明記。HoK Camp転載11/27の勝率/使用率/BAN率は黄忠50.91/0.41/0.02%、劉邦51.18/0.28/0.02%。相性は技能に基づく定性候補のみ。動画は認証チャンネル・タイトル・公開日確認、本編の現行一致未検証。
- **ロスター**：[HoK Hub一覧](https://hub-game.com/hok/en/heroes)の12/07表示120件の英語名（Flowbornの括弧前の空白を正規化）を実データと比較。欠落0、余剰0、ID・英語名重複0。公式[ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行のみで常設総数未確定。120は候補数。[HoKStats調整履歴](https://hokstats.gg/patch-notes/)は12/07閲覧時の最新掲載12/03、今回2体は対象外。
- **実データ進捗**：候補120、参考レーン120、技能概要54（+2）、部分以上のLv別数値表48（+2）、個別動画25（+2）、完全検証0。概要残66、数値表残72。
- **保存・検査**：[37e02b0](https://github.com/zmew/kyavet-site/commit/37e02b0e8ef969d164c136a7476e26923ff22edb)をコミット指定で再取得し全文一致。変更対象データは黄忠・劉邦のみ、CSS不変、JSON・全表の列数・一意性正常。簡易DOMで実際のJSを実行しトップ120件/54件、黄忠検索1件、120件の詳細生成、劉邦の資料不一致注記と動画、黄忠の対タワー補正と動画の表示を確認。実ブラウザ・スマホ実機・折りたたみの実操作は未確認。MLBB変更なし。
- **公開**：前回最終台帳の[Pages run](https://github.com/zmew/kyavet-site/actions/runs/47584951208)は成功。今回攻略の[Pages run](https://github.com/zmew/kyavet-site/actions/runs/47716340802)は台帳作成時点で進行中。独自ドメインとPages代替URLはWeb取得不可、公開画面の直接到達・実ブラウザ操作は未検証。

## 2026-12-06：呂布・伽羅の攻略追加と全120件の表示テンプレート実行検査

- **呂布（Lu Bu、ID74）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/lu-bu)、[日本語](https://hub-game.com/hok/ja/heroes/lu-bu)、[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/lu-bu)を12/06照合。パッシブ・全3技能、S1基礎600〜1200＋追加物攻200%、非強化時物理貫通35%（7/2調整）、S2最大3重シールドと回復、ULT打ち上げ・領域防御を登録。S1/ULTの全Lv別CD、パッシブ中間Hero Lvは未照合。公式人物ページは名称補助のみ。非公式[対面解説動画](https://www.youtube.com/watch?v=JdEjwFYozB4)（2025-01-14）を旧版と明記。
- **伽羅（Garo、ID49）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/garo)、[日本語](https://hub-game.com/hok/ja/heroes/garo)、[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/garo)を12/06照合。盾に対する追加ダメージ50%、S1射程+125・射撃間隔+25%・MP50/攻撃、S2の沈黙0.5秒と爆発、ULTの会心率・移速・会心減速を登録。2025-12-16調整後のS1基礎32〜64＋追加物攻7%、S2初撃300〜600＋60%・爆発600〜1200＋120%を反映。S1全Lv別CDとMP回復の厳密な計算、ULT消滅後のバフ時間は未確認。[公式Advanced Tutorial](https://www.youtube.com/watch?v=HUL9AhY4Wsc)（認証チャンネル、2024-09-12）を登録したが本編と現行仕様との照合は未完了。
- **装備・相性**：各2参考ビルド・アルカナ・フラッシュを登録（Popular 2026-08-28時点であり最新最適性未保証）。11/27 Camp転載の勝率/使用率/BAN率は呂布48.57/1.03/0.25%、伽羅52.98/1.29/0.29%。対面別勝率ではなく、個別相性は定性候補。主要レーン以外は未検証。動画は公開日・チャンネル・説明欄を確認、本編未照合。
- **ロスター**：[HoK Hub一覧](https://hub-game.com/hok/en/heroes)から12/06に120名称を再取得し、Flowborn括弧前空白を正規化して実データと比較：欠落0・余剰0・ID/英語名重複0。[METAMMO](https://metammo.com/honor-of-kings-guide/heroes)は113人＋AoV試用3人と記載。113+3+Flowbornの形態差4=120という数え方は整合するが、常設・試用枠の実機確認とは別。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行のみで公式総数未確定。12/03の[告知転載](https://wiki.bittopup.com/hok/news/d073ef8aaad80a4bd5aaf75a394f99d99f57)と[調整履歴](https://hokstats.gg/patch-notes/)を再確認。今回2体は12/03対象外。
- **進捗（実データ）**：候補120、参考レーン120、スキル概要52（+2）、部分以上のLv別表46（+2）、個別動画23（+2）、完全検証0。概要残68、数値表残74。件数は登録・部分照合の有無であり全技能完了ではない。
- **保存・テスト**：[4bacb81](https://github.com/zmew/kyavet-site/commit/4bacb8156eb9db87b904b31c9ec20166d401d243)をコミット指定で再取得し全文一致。変更データは2体のみ、全数値表列数・JSON解析・一意性正常、CSS不変。初めて簡易DOMスタブで実際のJavaScriptを実行し、トップ画面の120件/52件表示、伽羅の検索結果1件、全120件の詳細HTML生成、追加2体の数値表・動画・未検証表示を確認。実ブラウザのレイアウト・ネイティブ折りたたみ操作・スマホ実機とは区別する。旧MLBB版変更なし。
- **公開**：前回最終台帳の[Pages run](https://github.com/zmew/kyavet-site/actions/runs/47447396175)のbuild/deploy/report-build-statusは全成功。今回攻略[Pages run](https://github.com/zmew/kyavet-site/actions/runs/47584864596)は照合時点で進行中。独自ドメインとPages代替URLへの直接curlは双方DNS解決失敗、Web取得も失敗。公開ページ動作は未確認。

## 2026-12-05：アタ・タイガーの先行更新記録／溟月・李白の追加、12/03対象8体の技能概要整備

- **先行コミット**：[30161b5](https://github.com/zmew/kyavet-site/commit/30161b5dc2db677537e1ec991d7e30d5b0c70723) は実行開始時に既に保存済み。アタ（ID10）・タイガー（Pei、ID92）の全4/8技能概要、部分数値、旧参考装備、参考非公式動画各1本を登録していることを実ファイルで確認。アタS1基礎435〜870・追加HP12%、タイガー人型S1 CD7.5〜6秒・両形態S2消費45など12/03調整を反映。詳細は[アタの資料](https://hub-game.com/hok/en/heroes/ata)・[タイガーの資料](https://hub-game.com/hok/en/heroes/pei)を個別ページに保持。本回でこれら2体を書き直してはいない。
- **溟月（Haya、ID54）**：[HoK Hub](https://hub-game.com/hok/en/heroes/ming-yue)・[HoKStats](https://hokstats.gg/heroes/haya/)の技能・パッチを12/05照合。11/17のS1累積減速、幻境反射（敵への33%ダメージ・自分への回復）、ULT軽減30/45/60%・盾470/705/940＋追加HP7%・CD進行加速60%を反映。12/03のS1基礎350〜700＋魔攻70%、印確定100〜200＋魔攻18%、S2主弾120〜240＋魔攻24%・副弾55〜110＋魔攻11%を採用。CD進行加速をCD短縮率と同一視しない。旧技能表の未変更項目は旧資料と明示し、S1/S2全Lv別CD・実機は保留。
- **李白（Li Bai、ID66）**：[HoK Hub](https://hub-game.com/hok/en/heroes/li-bai)・[Scrim Lab](https://hok-scrim-lab.com/ja/heroes/li-bai)・[公式人物ページ](https://world.honorofkings.com/zlkdatasys/ip/hero/en/131.html)を12/05照合。剣気4スタックでULT解禁、S1二段突進・三段目帰還、S2/ULT対象指定不可、7/30の剣陣内通常攻撃回避を記載。12/03のS2基礎185〜370＋追加物攻60%、剣陣300〜600＋追加物攻100%を反映。旧CD、ULT全Lv別CD、現行実機は未確認。対面候補は定性資料のみ。
- **動画・装備・統計**：[溟月公式Basic Tutorial](https://www.youtube.com/watch?v=mW9i1iYWJr4)（2026-01-18）と[李白公式Advanced Tutorial](https://www.youtube.com/watch?v=D4fSqZ9sxaE)（2024-08-17）の認証チャンネル・公開日を確認し登録。いずれも旧版で、映像本編の現行仕様照合は未完了。装備は各2構成、アルカナ・スペルは8/28 Popular資料。HoK Camp転載の11/27統計は溟月43.84/0.77/2.4%、李白53.05/0.62/0.18%（勝率/使用率/BAN率）。12/03調整前で、対面勝率ではない。
- **パッチ・ロスター**：[12/03告知転載](https://wiki.bittopup.com/hok/news/d073ef8aaad80a4bd5aaf75a394f99d99f57)（12/02公開）、[HoKStats履歴](https://hokstats.gg/patch-notes/)を12/05確認。12/03対象8体すべてに技能概要が存在することを確認（全項目完了ではない）。[HoK Hub英語120件](https://hub-game.com/hok/en/heroes)の掲載名を抜き出して再比較し、Flowborn括弧前の空白を正規化して欠落・余剰0件。ID・英語名重複0件。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)の静的内容から公式常設人数は確定できず、試用枠・未実装監視は継続。
- **実ファイル再集計**：120候補、参考レーン120、技能概要50/120、部分以上のLv別数値44/120、動画21/120、完全検証0。前回12/04台帳（46/40/17）からそれぞれ+4、うち先行コミット2体と今回2体。概要残70、数値表残76。
- **保存・検査**：[86d7e5e](https://github.com/zmew/kyavet-site/commit/86d7e5e558c649df4214ee6a9051d7bc0e344726)をコミット指定で再取得し全文一致。JSON解析、120件、ID/英語名一意性、全数値表列数、変更対象2体のみ、CSS不変を確認。既存折りたたみのJS構造は変更なし、ブラウザ実行は未確認。MLBBファイルへの変更なし。
- **公開状況**：前回最終台帳[acfa658のPages](https://github.com/zmew/kyavet-site/actions/runs/47230955783)と先行[30161b5のPages](https://github.com/zmew/kyavet-site/actions/runs/47446612132)は成功。今回[86d7e5eのPages](https://github.com/zmew/kyavet-site/actions/runs/47447304541)は台帳記載時点で進行中。独自ドメイン・代替URLのWeb取得は失敗し、実際の配信・スマホ実機確認は未完了。

## 2026-12-04：12/03本番パッチ8体の反映・孫悟空／エリンの詳細攻略追加

- [公式ニュース一覧](https://www.honorofkings.com/global-en/news-list.html)は12/02公開・12/03全サーバー更新を掲載。[公式告知](https://www.honorofkings.com/news-detail.html?content_id=d073ef8aaad80a4bd5aaf75a394f99d99f57&father_content_id=d073ef8aaad80a4bd5aaf75a394f99d99f57)の本文は動的のため、[日本語転載](https://wiki.bittopup.com/ja/hok/news/3dd82764a6445a4e89a9f1fad954cd0e5a44)・[英語転載](https://wiki.bittopup.com/hok/news/d073ef8aaad80a4bd5aaf75a394f99d99f57)・[HoKStats調整履歴](https://hokstats.gg/patch-notes/)を12/04照合。8体の対象は既存エントリにすべて存在。
- **孫悟空（ID104）**：[HoK Hub](https://hub-game.com/hok/en/heroes/wukong)の旧技能表・装備と12/03告知を区別。S2分身の基礎320〜640＋追加物攻100%、対ボス25〜50%増加、対象外ボスを除くミニオン・モンスター残HP15%未満斬殺、ULT刻印240/360/480＋追加物攻65%、筋斗雲帰還を記載。旧加速・旧対モンスター確定ダメージは現行として掲載しない。旧CD・会心条件・実機は未確認。
- **エリン（ID35）**：[HoK Hub](https://hub-game.com/hok/en/heroes/erin)の旧技能・装備と12/03告知を照合。強化AA倍率124%物攻、魔攻100ごとの加速25〜50・最大675、ULT基礎76〜152・物攻38.5%・魔攻28%、ULT中S1可を掲載。ULT中間値は未確認、発射間隔の増減は日英表現差により保留。
- **ミーユエ（ID83）**：11/26の旧攻略を刷新。S2追加リンク2/3/4体、回復・ダメージ基礎35〜70、リンク終了後CD6.5〜5秒、召喚物の対非ヒーロー100%増加、ULT CD25/22.5/20秒。旧吸収・旧対モンスター半減・吸収依存の有利候補を撤去し、旧仕様の残存は未確認とした。
- **その他5体**：鬼谷子S2、タイガー（Pei）パッシブ/S1/S2、溟月（Haya）S1/S2、アタS1、李白S2の調整値を個別折りたたみメモに掲載。鬼谷子の旧技能概要にも追記。残り4体は全技能未照合であり、概要数・Lv別表数に加えない。鬼谷子も表未整備。
- **装備・統計**：孫悟空・エリンは8/28のゲーム内Popular参考構成各2件、英語装備・アルカナ表記で登録。11/27 Camp統計転載は孫悟空48.2/1.2/0.6%、エリン50.3/1.5/0.1%、ミーユエ49.4/0.7/1.0%（勝率/使用率/BAN率）。すべて12/03調整前、レーン別限定集計か不明。相性は定性候補。刷新後の公式動画の個別URL・本編一致は未確認、追加なし。
- **ロスター**：[HoKStats一覧](https://hokstats.gg/heroes/)と[Camp統計転載](https://hokstats.gg/official-popularity/)で120候補を維持。今回は独立の全名寄せは行っていない。公式常設実装総数・試用枠・新ヒーロー本番実装状況は未確定。
- **進捗**：候補120、ID・英語名重複0、参考レーン120、全技能概要46/120（+2）、Lv別数値表40/120（+2）、動画17体（増減なし）、12/03パッチメモ8体、完全検証0。概要残74、数値表残80。
- **保存**：[f119ac5](https://github.com/zmew/kyavet-site/commit/f119ac592fcb1cc1d4e9704b523c687b192a172c)に8体のデータと調整メモ表示を保存し、コミット指定で再取得して全文一致、JSON解析、一意性、数値表の全列数、CSS不変を確認。実行時JS・実機表示未検証。独自ドメイン・GitHub Pages代替URLはWeb取得失敗。MLBB版は変更なし。
- **Pages**：取得時点のActions一覧：f119ac5 in_progress/未確定（https://github.com/zmew/kyavet-site/actions/runs/47230856916）、a79474b completed/success（https://github.com/zmew/kyavet-site/actions/runs/46992163504）、32884d1 completed/cancelled（https://github.com/zmew/kyavet-site/actions/runs/46992064501）、4769e75 completed/success（https://github.com/zmew/kyavet-site/actions/runs/46773213929）、ae48e9e completed/cancelled（https://github.com/zmew/kyavet-site/actions/runs/46773123855）、1512ca3 completed/success（https://github.com/zmew/kyavet-site/actions/runs/46540849031）、ecff768 completed/success（https://github.com/zmew/kyavet-site/actions/runs/46540745652）、42f4b90 completed/success（https://github.com/zmew/kyavet-site/actions/runs/46325962517）。公開URLの到達とは区別する。

## 2026-12-03：バタフライ刷新・仁傑の技能照合／未実装候補監視
- **バタフライ（ID15）**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/butterfly)・[日本語](https://hub-game.com/hok/ja/heroes/butterfly)・[Scrim Lab](https://hok-scrim-lab.com/heroes/butterfly)・[Level Infinite公式11/18発表](https://press.levelinfinite.com/en/Honor-of-Kings-Celebrates-The-Grand-Hero-Fiesta-with-the-Unveiling-of-)・[11/20解説](https://www.yoveya.com/blog/en/posts/honor-of-kings-november-17-butterfly-dr-bian-haya-upgrades-2026)を12/03閲覧。個別技能表が11/17未更新のため、変更履歴を優先。S1基礎340＋追加物攻110%・盾525＋追加HP8%、S2基礎250＋追加物攻80%・使用時攻速・次の3AA二連撃、ULT基礎450＋追加物攻150%・即時回復・任意対象AAでS1/S2 CD10%短縮を反映。パッチ明記のLv増分から展開した数値と旧資料CDを区別。旧効果の維持、強化AA倍率、現行CDは実機未照合。
- **仁傑（ID26）**：[英語](https://hub-game.com/hok/en/heroes/di-renjie)・[日本語](https://hub-game.com/hok/ja/heroes/di-renjie)・[HoKStats](https://hokstats.gg/heroes/di-renjie/)・[公式人物ページ](https://world.honorofkings.com/zlkdatasys/ip/hero/m/pt-br/133.html)を12/03閲覧。通常攻撃5スタック、S1令牌6枚、S2デバフ解除と短時間無敵、ULT物防/魔防50%低下・1秒スタンを掲載。全アクティブ技能の掲載CD/基礎値を登録。ULT倍率の資料内不整合・青令牌全Lv・S2無敵時間は保留、S1追加物攻の日英差を注記。
- **装備・レーン・相性**：各2構成、アルカナ、スペルは8/28取得の旧Popularセット。刷新後の最適装備は未確定。[11/27 Camp統計転載](https://hokstats.gg/official-popularity/)はバタフライ50.1%/2.2%/2.7%、仁傑51.5%/0.8%/0%（勝率/使用率/BAN率、丸め値、レーン限定集計か不明）。相性は定性候補。有利個別名・対面勝率・他4レーンは未照合。
- **動画**：[バタフライ／CrisHeroes](https://www.youtube.com/watch?v=JuKA6s3e-sc)（11/18刷新翌日）、[仁傑／ROYA1022](https://www.youtube.com/watch?v=XGH4ZROGzQk)（2025-05-17）を非公式参考動画として登録。タイトル・説明欄のみ確認、公式技能動画・映像と現行の一致未検証。
- **ロスター**：[HoKStats一覧](https://hokstats.gg/heroes/)とCamp転載は120件。11/27全名寄せ結果を維持（本日独立全件比較なし）。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的5行、[公式Camp](https://camp.honorofkings.com/)も本文取得不可。常設実装数未確定。[11/27外部記事](https://bittopup.com/article/hok-new-heroes-ma-chao-change-catboom-gingie)ではMa Chao、Chang'e、Catboomはテストサーバー、Gingieは予告段階との報告。本番実装確認がないため120件には加えず監視対象とする。[パッチ一覧](https://hub-game.com/hok/en/patches)の最新掲載は11/17。以降の変更がないとは断定しない。
- **進捗**：候補120、ID・英語名重複0、参考レーン120、技能概要44/120（+2）、Lv別数値・CDの一部以上38/120（+2）、個別動画17体（+2）、完全検証0。概要残76、数値一部も未照合82。
- **保存・公開**：[32884d1](https://github.com/zmew/kyavet-site/commit/32884d10ca01eb4bae44e625a5e5e2c23c3ab7b3) 保存後に再取得して全文一致。ID15/26のみデータ変更、JSON解析・一意性・全数値表の列数・CSS不変・JS制作日以外不変を検査。[前回台帳のPages](https://github.com/zmew/kyavet-site/actions/runs/46773213929)成功、[今回攻略のPages](https://github.com/zmew/kyavet-site/actions/runs/46992064501)照合時進行中。独自ドメインのWeb取得失敗。JS実行・スマホ実機操作は未確認。MLBB版変更なし。

## 2026-12-02：干将・莫耶／女媧の4アクティブ技能照合
- **干将・莫耶（ID46）**：[英語技能・装備](https://hub-game.com/hok/en/heroes/ganjiang-moye)・[日本語技能](https://hub-game.com/hok/ja/heroes/ganjiang-moye)・[Scrim Lab調整履歴](https://hok-scrim-lab.com/heroes/gan-mo)を12/02閲覧。パッシブと4アクティブ、S1のCD・魔防低下、S2/S3の共有ストック補充と基礎値、ULTのCDを登録。3/11の飛剣基礎325＋魔攻45%・剣気75＋魔攻12%を照合。S1のヒット数の日英記述差、パッシブのHero Lv15剣気285とスキルLv6の150の関係は未確定。合算・補間せず記載した。
- **女媧（ID91）**：[英語技能・装備](https://hub-game.com/hok/en/heroes/nuwa)・[日本語名称](https://hub-game.com/hok/ja/heroes/nuwa)・[7/16調整](https://hub-game.com/hok/en/patches/2026-07-16)・[HoKStats履歴](https://hokstats.gg/heroes/nuwa/)を12/02閲覧。パッシブ、4アクティブ、S1/S2/S3の4Lv表・ULTの3Lv表、マトリックスと転移を記載。7/16融合・衝突の基礎180＋魔攻35%と別技能接触の爆発210＋魔攻40%を区別し、転移詠唱の魔攻依存廃止、5月ULT弱体化後の600＋魔攻115%を反映。融合の合計・判定・距離補正、パッシブ中間Hero Lvは未実測。
- **レーン・装備・相性**：各2参考構成、アルカナ・スペルは8/28取得Popularセット。干将・莫耶の装備は共通でアルカナ3枠のみ違う。女媧は靴と緑アルカナが異なる。[11/27 Camp統計転載](https://hokstats.gg/official-popularity/)では干将・莫耶49.7%/0.4%/0.1%、女媧53.8%/1.0%/0.6%（勝率/使用率/BAN率、丸め値、レーン限定集計か不明）。有利不利は非公式資料の定性候補、対面勝率ではない。女媧のMulanは相反する掲載のため保留。
- **動画**：[干将・莫耶／CLOVERM](https://www.youtube.com/watch?v=bVIZOEem9AA)（2024-08-10）と[女媧／Boomking HOK](https://www.youtube.com/watch?v=gbORUXd8dv4)（2026-07-22）を非公式参考動画として登録。タイトル・説明欄確認のみ。本編と現行仕様の一致・個別公式動画は未検証。
- **ロスターとパッチ**：[HoK Hub](https://hub-game.com/hok/en/heroes)および11/27 Camp転載は120件、公式[ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的取得5行で全名簿未取得。外部全名寄せは11/27の結果を維持（今回独立した全件再比較は未実施）。常設実装数・試用区分は未確定。[調整一覧](https://hub-game.com/hok/en/patches)の最新掲載11/17に両者なし。公式ニュース一覧の動的本文取得不可で、11/17以降の変更がないとは断定しない。
- **進捗**：候補120、ID/英語名重複0、参考レーン120、技能概要42/120（+2）、Lv別数値・CDの一部以上36/120（+2）、個別動画リンク15体（+2）、完全検証0。概要残78、数値一部も未照合84。
- **保存・公開**：[ae48e9e](https://github.com/zmew/kyavet-site/commit/ae48e9edb48ac42636d667c4d43a23b47f2f67f8)を保存後に再取得し全文一致。変更キャラID46/91のみ、JSON・一意性・全数値表の列数を確認、CSS不変、JSの制作日更新。コミット差分はhok/index.htmlのみ。CI status・PR向けworkflow検索は空、Actions画面・独自ドメイン・代替Pages URLのWeb取得失敗。今回のデプロイ成否・公開到達・JS実行・スマホ実機操作は未確認。旧MLBB版変更なし。

## 2026-12-01：貂蝉・甄姫の技能・数値照合／公式操作性改善動画
- **貂蝉（ID28）**：[英語技能・装備](https://hub-game.com/hok/en/heroes/diaochan)・[日本語名称](https://hub-game.com/hok/ja/heroes/diaochan)・[別資料のパッチ履歴](https://hok-scrim-lab.com/ja/heroes/diaochan)を12/01閲覧。4印で確定ダメージ・回復・減速、S2命中位置依存で最大3秒CD短縮、ULT陣内のS1/S2短縮、全アクティブ技Lv別基礎値・CDを登録。2026-02-05のパッシブ基礎140〜280とS1魔攻倍率55%を照合。パッシブ中間Hero Lv、ULT短縮率・持続、S2の無敵時間は未確認。
- **甄姫（ID63）**：[英語技能・装備](https://hub-game.com/hok/en/heroes/zhen-ji)・[日本語名称](https://hub-game.com/hok/ja/heroes/zhen-ji)・[別資料のパッチ履歴](https://hok-scrim-lab.com/id/heroes/lady-zhen)を12/01閲覧。印3段の凍結、S1の氷柱・自分を3秒無敵にする効果、S2跳弾5/6/7回、ULT初回90%減速と5秒水域を登録。S1は表示CD8秒のみ、S2/ULTの全Lv CDを掲載。3/26調整後のS2基礎230＋魔攻40%を照合。S1の減速の適用範囲、パッシブ中間値は未検証。
- **ビルド・レーン・相性**：各2構成、アルカナ・スペルは8/28取得Popularセット。11/27 Camp統計の[HoKStats転載](https://hokstats.gg/official-popularity/)では貂蝉48.6%/0.7%/0.1%、甄姫51.1%/0.8%/0%（勝率/使用率/BAN率、丸め値。レーン限定集計か不明）。Clashの貂蝉は外部掲載候補で適性未検証。対面・コンボは技能に基づく定性評価で個別対面勝率ではない。
- **動画**：[貂蝉 Hero Basic Tutorial](https://www.youtube.com/watch?v=iEGMUh4m7ss)（Honor of Kings Philippines名義、2024-10-31）と[甄姫・王昭君の操作性改善告知](https://www.youtube.com/watch?v=4KOrHpVIIR8)（Honor of Kings公式、2026-04-27公開・4/29更新予告）を確認・登録。後者は全技解説ではない。いずれもタイトル・説明欄を確認し、映像本編と現行技能の一致は未検証。
- **ロスター・パッチ**：11/27 Camp転載は120/120掲載。公式[ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的取得が5行のみで公式総数・試用区分は未確定。全名寄せは11/27の外部照合を維持（本日独立した全件再名寄せは未実施）。[調整一覧](https://hub-game.com/hok/en/patches)の最新掲載は11/17、両者は対象外。
- **進捗（GitHub再取得）**：候補120、ID/英語名重複0、参考レーン120、技能概要40/120（+2）、Lv別数値・CDの一部以上34/120（+2）、個別動画リンク13体（+2、公式・非公式・告知を含む）、完全検証0。概要残80、数値一部も未照合86。
- **保存・公開**：[ecff768](https://github.com/zmew/kyavet-site/commit/ecff768b189cf5f702baf4b9b107a47cd58fdea7)保存後に再取得し全文一致。JSON、一意性、数値表列数を保存前検査。変更キャラID28/63のみ、CSS不変、JSの制作日を更新。コミット差分はhok/index.htmlのみ。前回最終台帳の[Pages実行](https://github.com/zmew/kyavet-site/actions/runs/46325962517)はbuild/deploy/report-build-status全成功をActions jobs APIで再確認。今回コミットのCI statusおよびPR向けworkflow検索は空でデプロイ成否未確認。独自ドメインと代替Pages URLのWeb取得失敗、ブラウザ実動作・スマホ実機未確認。旧MLBB版変更なし。

## 2026-11-30：東皇太一・漸離の技能・数値照合／Pages実行確認
- **東皇太一（ID30）**：[英語技能・装備](https://hub-game.com/hok/en/heroes/donghuang-taiyi)・[日本語](https://hub-game.com/hok/ja/heroes/donghuang-taiyi)・[HoKStats](https://hokstats.gg/heroes/donghuang/)を11/30閲覧。最大3オーブ、命中時のHP回復・割合ダメージ、S1命中時CD・MP半減、S2第3弾の1秒スタン、ULT2秒抑圧とダメージ共有を登録。S1/ULTのLv別CD、S1/S2の基礎値を掲載。S2は表示CD6秒のみ、全Lv別CD・第2弾の減速率・共有処理は未確認。Clashは外部分類のみ、Roam専用支援装備は未照合。
- **漸離（ID47）**：[英語技能・装備](https://hub-game.com/hok/en/heroes/gao-jianli)・[日本語](https://hub-game.com/hok/ja/heroes/gao-jianli)・[HoKStats](https://hokstats.gg/heroes/gao/)を11/30閲覧。強化通常攻撃、S1跳弾、S2追加ダッシュ・回復・軽減、ULT5秒範囲攻撃と敵人数依存の軽減を記録。全アクティブ技Lv別CD・基礎値、S1の2026年5月強化後340＋魔攻47%を照合。パッシブ中間Hero Lv、軽減の重複処理・ボス補正は未実測。
- **ビルド・動画**：両者の8/28取得Popularセット各2構成とアルカナ・スペルを参照。相性・コンボは定性的考察で対面勝率ではない。[東皇太一／zhoufan-Hok](https://www.youtube.com/watch?v=OKz0ErguaJ4)（2026-03-16）、[漸離／2Familton](https://www.youtube.com/watch?v=fE5JeuH0Sp4)（2025-03-01）の非公式動画を追加。タイトル・説明欄確認のみ、本編・現行一致未照合。公式動画は未登録。
- **ロスター・統計**：[HoKStats Camp転載](https://hokstats.gg/official-popularity/)で11/27統計・11/28確認・120/120掲載を確認。今回2体の主要レーン統計をこの日付に更新（東皇太一Roam 47.8%／漸離Mid 51.1%、丸め値）。外部全名寄せは11/27の結果を維持し、今回全名再比較は未実施。[公式ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的取得で名簿を抽出できず、常設人数・試用区分は未確定。[調整一覧](https://hub-game.com/hok/en/patches)最新掲載11/17に両者なし。11/20テスト更新は本番と区別。
- **進捗（再取得）**：候補120、ID・英語名重複0、参考レーン120、技能概要38/120（+2）、Lv別数値・CDの一部以上32/120（+2）、個別動画リンク11体（+2）、完全検証0。概要残82、数値一部も未照合88。
- **保存・公開**：[9aeac34](https://github.com/zmew/kyavet-site/commit/9aeac34ed219238d182d8ae16907ac4711566b59)を保存・再取得し全文一致。変更キャラID30/47のみ、JSON・一意性・数値表列数を確認。CSS不変、JSは制作日表記のみ変更。[11/29最終コミットのPages実行](https://github.com/zmew/kyavet-site/actions/runs/46202565458) はActions APIで成功を確認。[今回の攻略更新Pages実行](https://github.com/zmew/kyavet-site/actions/runs/46325905407) は in_progress/未確定。 独自ドメイン・代替Pages URLはWeb取得エラーかつcurl DNS解決不可。ブラウザ実動作・スマホ実機は未検証。旧MLBB版変更なし。

## 2026-11-29：墨子・張良の技能・数値照合
- **墨子（ID86）**：[英語技能](https://hub-game.com/hok/en/heroes/mozi)・[日本語](https://hub-game.com/hok/ja/heroes/mozi)・[HoKStats](https://hokstats.gg/heroes/mozi/)を11/29閲覧。通常攻撃4回目の0.75秒ノックバック、盾最大3段、S2の1秒スタン・4秒領域、ULT最大3.3秒の障壁を登録。S1/ULTのLv別CDと全アクティブ技の資料掲載基礎値を記録。S2は表示CD7秒のみで全Lv値は未確認。2026-01-08のS2消費MP50→40と整合。Camp統計は11/06のMid、Roamは外部掲載。8/28取得のローム参考装備1構成・アルカナ・スペルを登録し、Mid装備の最適性は未照合。
- **張良（ID69）**：[英語技能](https://hub-game.com/hok/en/heroes/zhang-liang)・[日本語](https://hub-game.com/hok/ja/heroes/zhang-liang)・[HoKStats](https://hokstats.gg/heroes/liang/)を11/29閲覧。パッシブ確定ダメージ、S1障壁と再接触の制約、S2の視界・最大2領域・3ストック・補充12秒、ULTの2.2秒抑圧と完遂条件を記録。S1/ULTのLv別CDと各技基礎値を登録。S2のLv別CD、CC耐性と抑圧の相互作用、パッシブ中間Hero Lvは未確認。8/28取得Mid参考装備2構成・アルカナ・スペルを登録。相性資料でMulanが有利・不利両方にあるため保留。
- **動画**：[墨子／2Familton](https://www.youtube.com/watch?v=GZDU1jq_cXs)（2025-02-17、非公式）、[張良／Honor of Kings South Asia Official](https://www.youtube.com/watch?v=RzO6SKntUa8)（2024-03-16、地域公式を名乗るチャンネル・認証未確認）をタイトル・説明欄で確認。両方旧版で本編・最新仕様一致は未照合。公式認証済み技能動画の完了件数には含めない。
- **ロスター・パッチ**：[HoK Hub一覧](https://hub-game.com/hok/en/heroes)は120候補、[調整一覧](https://hub-game.com/hok/en/patches)の最新掲載は11/17で今回2体は対象外。[公式英語ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は動的UIで全名簿抽出不可。外部全件名寄せは11/27照合結果を維持（今回独立した全件再名寄せは未実施）。公式常設人数・試用区分は未確定。
- **再取得後の進捗**：候補120、ID・英語名重複0、参考レーン120、技能概要36/120（+2）、Lv別数値・CDの一部以上30/120（+2）、個別動画リンク9体（+2、非公式・認証未確認も含む）、完全検証0。概要残84、数値一部も未照合90。
- **保存・公開**：[c5c93ac](https://github.com/zmew/kyavet-site/commit/c5c93ac24d94fcb1d44da7b00132abd2a9626145)を保存後に再取得し全文一致。JSON・ID/英語名の一意性・数値表列数を保存前確認。変更キャラ2体のみ、CSS不変、JSは制作日表記のみ変更。実行時検査・スマホ実機は未確認。独自ドメイン・代替Pages URL・Actions画面はWeb取得不可、PR用Actions取得は空のためデプロイ未確認。コミット差分はhok/index.htmlのみ、MLBBは変更なし。

## 2026-11-28：王昭君・小喬の技能・数値照合
- **王昭君（ID103）**：[英語技能・装備](https://hub-game.com/hok/en/heroes/wang-zhaojun)、[日本語名称](https://hub-game.com/hok/ja/heroes/wang-zhaojun)、[HoKStats](https://hokstats.gg/heroes/wang-zhaojun/)を11/28閲覧。全アクティブ技のLv別CD・基礎値、2.5秒凍結、移速・攻速低下、S1視界、ULTシールドを記録。7/16調整後のULT CD40/36/32秒を照合。パッシブの中間Hero Lv・実際の総ヒット数は未計測。
- **小喬（ID107）**：[英語技能・装備](https://hub-game.com/hok/en/heroes/xiao-qiao)、[日本語名称](https://hub-game.com/hok/ja/heroes/xiao-qiao)、[HoKStats](https://hokstats.gg/heroes/xiao-qiao/)を11/28閲覧。扇の往復・減衰、1.5秒打ち上げ、6秒間のULTと同じ敵への最大4回の命中、全アクティブ技Lv別CD・基礎値を記録。扇の復路減衰リセット等は未確認。
- **装備・相性**：両者は11/06取得Camp統計のMid分類と、8/28取得Popular装備各2構成・アルカナ・スペルを参照。最新最適性・他4レーン・対面勝率は未検証。相性・コンボは技能に基づく定性的考察。
- **動画**：[王昭君 / RendyTiktok](https://www.youtube.com/watch?v=drIwQvAshY4)（2026-08-26公開）のタイトル・説明欄を確認し、非公式かつ現行一致未確認と表示。小喬の適切な個別解説・両者の公式技能動画は未登録。
- **名簿・パッチ**：[HoK Hub一覧](https://hub-game.com/hok/en/heroes)は120候補を掲載。前回11/27の外部名寄せ結果を維持。公式[英語ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は動的表示で全名簿取得不可、国際版常設実装人数は未確定。[11/17調整一覧](https://hub-game.com/hok/en/patches)に両者は含まれない。後続の本番調整は確認できていない。
- **進捗（GitHub再取得値）**：候補120、ID・英語名重複0、参考レーン120、技能概要34/120（+2）、Lv別数値・CDの一部以上28/120（+2）、個別動画リンク7体（+1、非公式も含む）、完全検証0。概要残86、数値一部も未照合92。
- **保存・公開**：[f966997](https://github.com/zmew/kyavet-site/commit/f966997da7190875915853660659478c78507ece) 保存後に再取得し全文一致。変更されたキャラは2体のみ、JSON・ID/英語名一意性・数値表列整合を確認。CSS不変、JavaScriptは制作日表記のみ変更。JS実行・スマホ実機・折りたたみ操作は未確認。独自ドメインと代替Pages URLは取得不可。PR関連Actions取得は空で、Pagesデプロイの成否は未確認。MLBB版は変更していない。

## 2026-11-27：アンジェラ・妲己の技能照合／国際版外部名簿の再比較
- **アンジェラ（ID4）**：[英語技能表](https://hub-game.com/hok/en/heroes/angela)・[日本語](https://hub-game.com/hok/ja/heroes/angela)（11/27閲覧）。燃焼と移速スタック（最大10・3秒）、S1の同一対象2発目以降30%、S2の1秒スタンとLv別減速、ULT最大12hitとシールド・CC耐性を記録。パッシブ中間Hero Lv・渦の総tick数は未確認。
- **妲己（ID23）**：[英語技能表](https://hub-game.com/hok/en/heroes/daji)・[日本語](https://hub-game.com/hok/ja/heroes/daji)・[5/28パッチ](https://hub-game.com/hok/en/patches/2026-05-28)（11/27閲覧）。魔防低下36〜72/段・最大3段、対象指定1.5秒スタン、ULTの同一対象2発目以降50%、全アクティブ技能のLv別CDと基礎値を登録。5/28調整後のS1 CD5〜4秒、S2 CD10〜8秒を確認。パッシブの中間値は補間しない。
- **装備・相性**：両者の8/28取得Popularセット各2本を掲載。Mid統計は英語版の11/06取得分を基準とし、他4レーンの適性は未検証。相性は定性評価。アンジェラの[HoKStats個別ページ](https://hokstats.gg/heroes/angela/)には有利一覧とFAQの不整合があるため、有利名を保留。妲己の有利候補はアンジェラの技能相互作用の記載を参照。対面勝率なし。
- **動画**：[Angela / RichardGames](https://www.youtube.com/watch?v=Irs9E4Dkjaw)（2026-03-31）、[妲己 / Sh1n Boo](https://www.youtube.com/watch?v=n3Phpwie8_4)（2025-07-19）の公開タイトル・説明欄・日付を確認。非公式の参考動画で、本編と最新技能の一致は未確認。公式個別技能動画は未登録。
- **ロスター・パッチ**：[HoKStats国際版一覧](https://hokstats.gg/heroes/)の120件の英語名を11/27に再取得して比較、欠落0・余剰0・ID/名称重複0。Flowborn5形態込み。公式ポータルの静的本文は全名簿を抽出できず、公式常設人数は未確定。[更新一覧](https://hokstats.gg/updates/)では11/17本番調整・11/20テストサーバーを確認。今回2体は11/17対象外。これより後の本番調整は確認できていない。
- **再取得後の進捗**：候補120、技能概要32/120（+2）、Lv別数値・CDの一部以上26/120（+2）、参考レーン120/120、個別動画リンク6体（非公式も含む）、完全検証0。技能概要残88、数値一部も未照合94。
- **保存・公開**：[c4a950d](https://github.com/zmew/kyavet-site/commit/c4a950da44135495eadcd7be5034bf5941909434) を保存後に再取得し全文一致。JSON解析、ID・名前の一意性、全数値表の列数、CSS不変とdetails構造を確認。JS実行・スマホ実機操作は未確認。独自ドメイン・代替Pages URL・Actions画面の取得は失敗。デプロイ成功は未確認。MLBBは変更していない。

## 2026-11-26：カイザー・ミーユエの個別攻略
- **カイザー（ID59）**：[英語技能・数値](https://hub-game.com/hok/en/heroes/kaizer)・[日本語](https://hub-game.com/hok/ja/heroes/kaizer)・[HoKStats](https://hokstats.gg/heroes/kaizer/)（11/26閲覧）。単体命中時50%増加、S1帰還時回復/CD30%短縮、S2打ち上げ、ULT8秒強化とLv別CD/基礎値を登録。ULTのHP・移速の全Lv値や建造物へのパッシブ適用は未確認。装備2構成は8/28取得のJungle向け（スマイト）で、Clash構成は未照合。
- **ミーユエ（ID83）**：[英語技能・数値](https://hub-game.com/hok/en/heroes/miyue)・[日本語](https://hub-game.com/hok/ja/heroes/miyue)・[HoKStats](https://hokstats.gg/heroes/mi-yue/)（11/26閲覧）。召喚物最大6、ミニオン追加ダメージ、モンスター半減、S2リンク最大4秒、ULT2秒無効化、各技Lv別CD・基礎値を登録。パッシブ中間Hero LvとS2減速・回復の中間Lvを補間しない。8/28取得のClash向け参考装備2構成・アルカナ・バーサークを登録。Jungle構成は未照合。
- **相性・動画**：相性は技能の相互作用・外部編集判断を出典とし、対面勝率とは区別。ミーユエの[WhiteCoffee解説](https://www.youtube.com/watch?v=AT_QTDZlZe8)は2024-11-24公開の非公式旧版であり、映像本編と現行仕様の一致は未確認。両者の個別公式技能動画は未登録。
- **パッチ・名簿**：[11/17変更一覧](https://hub-game.com/hok/en/patches)に両者なし。[更新一覧](https://hokstats.gg/updates/)の11/20はテストサーバー。公式日本語ニュース・公式ヒーローポータルは静的取得で全本文・全名簿を取得できず、常設実装人数は引き続き未確定。外部ロスター名寄せは11/24の結果を維持。
- **進捗**：120候補、技能概要30/120（+2）、Lv別数値・CDの一部以上24/120（+2）、参考レーン120/120、個別動画リンク4体（公式技能動画に限らない）、完全検証0。技能概要残90、数値一部も未照合96。
- **保存・検証**：[7f0bd30](https://github.com/zmew/kyavet-site/commit/7f0bd30eedfd58ca8fe17faf0d8702563339adc9)を保存・再取得し全文一致。JSON120件・ID/英語名重複0・数値表の列整合、JavaScript構文、CSS不変・details/viewport存在を確認。公開URLと代替GitHub Pages URLは取得不可。Actions一覧も取得不可、PR用の実行取得では結果なしのためデプロイ未確認。実機・折りたたみ操作も未確認。MLBBは変更しない。

## 2026-11-25：アーサー・アレッシオ／有利候補欄と公式旧版解説
- **アーサー（ID9）**：[日](https://hub-game.com/hok/ja/heroes/arthur)・[英](https://hub-game.com/hok/en/heroes/arthur)および[7/30調整](https://hub-game.com/hok/en/patches/2026-07-30)を閲覧。パッシブの基礎回復100〜200と追加HP2.5%、S1基礎325〜650＋追加物攻100%、対象なしの短距離移動、S1/S2/ULTの資料掲載Lv別CDを登録。Jungleは外部一覧掲載のみで周回性能未実測。
- **アレッシオ（ID2）**：[日](https://hub-game.com/hok/ja/heroes/alessio)・[英](https://hub-game.com/hok/en/heroes/alessio)を閲覧。全技能、S1基礎値、S2/ULTのLv別CD、ULTの同一対象への2発目以降25%減衰を記録。S1は表示CD5秒のみ確認でき、Lv別CDは補間しない。パッシブ中間Lv、建造物・ボス補正は未確認。
- **動画**：[Honor of Kings LATAMの公式Alessio Tutorial](https://www.youtube.com/watch?v=YxbkbTiJdn8)（2024-09-02公開）を旧版参考リンクとして追加。認証済み公開元・タイトル・公開日を確認したが、映像本編および2026年現行仕様との一致は未検証。アーサーの公式個別動画は未登録。
- **相性・装備**：両者の2026-08-28 Popularセット各2本と定性的相性を記録。アーサーの有利候補は[HoKStats編集判断](https://hokstats.gg/heroes/arthur/)から登録。有利候補を個別画面に表示する処理を追加し、データなしは未照合とする。公式対面勝率ではない。Campの主要レーン統計は11/06取得分。
- **パッチ・名簿**：[HoK Hubパッチ一覧](https://hub-game.com/hok/en/patches)および[HoKStats更新一覧](https://hokstats.gg/updates/)で本番11/17・テスト11/20を区別。両者は11/17変更対象外。外部国際版[一覧](https://hokstats.gg/heroes/)は引き続き120件、公式[ポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は静的取得で全員を確認できず、常設実装・試用の区分は未確定。
- **進捗**：技能概要28/120（+2）、Lv別数値・CDの一部以上22/120（+2）、参考レーン120/120、動画リンク登録3体（公式スキンCG・非公式旧版も含むため全て公式技能動画ではない）、完全検証0。概要未照合92、数値一部も未照合98。
- **保存・検証**：[技能・画面更新 6d6cb21](https://github.com/zmew/kyavet-site/commit/6d6cb21a66ba5216742ec989bfdc0f4a2dd71a50)を保存後に再取得し全文一致。JSON120件、ID・英語名重複0、数値表の列整合、JavaScript構文、既存スマホCSS・折りたたみ構造を確認。ブラウザ実動作・実機未検証。公開URLは直接取得失敗、Pagesデプロイ未確認。変更はhok配下のみ。

## 2026-11-24：120候補の外部名簿完全一致・全件レーン検索／李元芳・劉備

- **名簿照合**：[HoKStats国際版ヒーロー一覧](https://hokstats.gg/heroes/)（2026-11-24閲覧）に掲載された120英語名を全件比較。候補側のみ0、資料側のみ0、ID・英語名の完全一致重複0。Flowborn5形態を含む。新規追加・削除なし。全120件に同一覧の掲載レーンを参考分類として登録し、レーン検索と個別適性欄に使用。掲載分類は勝率・適性の検証ではなく、未掲載レーンを不適性と断定しない。
- **鮮度**：[HoKStatsのCamp統計転載](https://hokstats.gg/official-popularity/)は2026-11-20の120/120収録（11/21確認と表示）。非公式転載であり、公式の常設実装数の確定とは区別する。[公式Camp](https://camp.honorofkings.com/)と[公式ポータル](https://world.honorofkings.com/ipworld/es/champion.html)の取得結果から全一覧を抽出できず、国際版の常時実装・試用限定の区別は未完了。
- **李元芳（Fang、ID36）**：[日](https://hub-game.com/hok/ja/heroes/li-yuanfang)・[英](https://hub-game.com/hok/en/heroes/li-yuanfang)の技とLv別表、[HoKStats](https://hokstats.gg/heroes/fang/)の参考相性。モンスター追加物理ダメージはヒーローLv1/15で7.5%/15%、S2移動中ターゲット不可。FarmとJungle候補を区別し、スマイト付き旧参考セットはJungle用と明示。刻印の建造物適用・攻城速度は未確認。
- **劉備（Liu Bei、ID71）**：[日](https://hub-game.com/hok/ja/heroes/liu-bei)・[英](https://hub-game.com/hok/en/heroes/liu-bei)で全技能とLv別表、[HoKStats](https://hokstats.gg/heroes/liu-bei/)で定性的な相性を照合。7/2調整後のS1基礎110〜220＋物攻22%、ULT追加HP15%を採用。ULTの盾はモンスターへの与ダメージの20%で補充、散弾追加効果はタワーに適用されない。パッシブのヒーローLv中間値は掲載しない。
- **出典区分**：閲覧日11/24、旧Popular装備・アルカナ・スペルの資料取得日8/28。 [パッチ一覧](https://hub-game.com/hok/en/patches)の最新掲載は11/17で両者は対象外。公式日本語ニュース一覧は動的本文を取得できなかったため公式数値の独立確認とは扱わない。公式個別動画は未登録。相性は対面別勝率ではない。
- **GitHub保存**：[外部名簿・レーン検索 d2923cf](https://github.com/zmew/kyavet-site/commit/d2923cf44fc7b71c5e1709d521ee6090df0239d4)、[2体技能・数値 1912cd8](https://github.com/zmew/kyavet-site/commit/1912cd80c8e22ff3c3b19006dc9e7568559f01cd)。両更新後に再取得し全文一致、120件JSON解析・重複0、全数値表列整合、CSS維持を確認。
- **進捗**：技能概要26/120（+2）、Lv別数値・CDの一部以上20/120（+2）、外部名簿の掲載レーン120/120（適性完全検証ではない）、全所定項目の完全検証0。概要未照合94、数値が一部も未照合100。公式動画、現行装備、全レーン適性、実機・公式名簿の確定は未了。
- **公開**：11/24に https://kyavet.com/hok/ のWeb取得を試みたが失敗。公開画面とスマホ実機・折りたたみ操作は未確認。GitHub保存は公開成功と区別する。変更はhok配下のみ。

## 2026-11-23：Farmレーン後羿・魯班7号を資料照合（11/17強化後の数値に注意）

- **対象**：后羿（Hou Yi、ID 56）、魯班7号（Luban No.7、ID 76）。候補120件の既存2エントリにパッシブ・S1/S2/ULT・日本語技名・技能レベル別の確認可能なCD/数値・参考コンボ・得意行動・弱点・対策・Farm適性・装備2構成・アルカナ・スペル・出典を登録。**公式の個別スキル実演動画は未検証のため追加していない**。
- **后羿**：2026-11-23に[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/hou-yi)と[英語](https://hub-game.com/hok/en/heroes/hou-yi)を照合。2026-11-05のS1強化に対応し、基礎125/150/175/200/225/250および物攻80%を記録。S2 CD7/6.7/6.4/6.1/5.8/5.5、ULT CD45/40/35を転記。パッシブの攻撃速度はヒーローLv1とLv15の端点のみ。S1のLv別CDは資料不足なので10秒の表示値のみ。パッシブとS1は建造物にも追加攻撃できるが、**実際のタワー破壊速度は未計測**。
- **魯班7号**：2026-11-23に[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/luban-no-7)・[英語](https://hub-game.com/hok/en/heroes/luban-no-7)と[11/17変更履歴](https://hub-game.com/hok/en/patches)を突合。**資料の技能本文は11/17更新前**のため、パッシブの対ヒーロー基礎65〜130→70〜140、最大HP4%→4.5%、S2の追加物攻倍率100%→125%をパッチ履歴で補正。S1/S2/ULTの表は技能本文で確認でき、11/17変更告知のない項目だけ掲載。**パッシブの中間ヒーローLv数値、S1全Lv別CD、建物破壊タイムは未検証**。
- **公式パッチ出典**：[HoK日本語公式ニュース一覧](https://www.honorofkings.com/jp/news-list.html)に11/05の后羿強化と11/17の魯班7号強化が掲載。公式告知による「調整対象」と、第三者資料による「具体的な数値」を区別した。11/23に確認した公開ニュース一覧では、これらの後に両者を再変更した確証は得られなかった（未公表修正や実機との差異は否定できない）。
- **データ鮮度**：HoK Camp採用レーンの集計は**2026-11-06**。装備・アルカナ・スペルは**2026-08-28のPopular**。2026-11-23現在の推奨最適解、公式対面勝率、単独ボス・攻城DPSの保証ではない。5レーン中のFarm以外は未検証と表示。
- **ロスター照合**：候補数は引き続き**120エントリ**（Flowborn5形態を個別計上）、ID・英語名の完全一致重複なし。公式ポータルの動的ロスター全件抽出は未完了で、国際版の公式確定総人数・期間限定の扱いは未確定。候補を新規実装扱いで追加していない。
- **GitHub上の再計数**：技概要 **24/120**（前回22→+2）、Lv別数値/CDを一部以上 **18/120**（前回16→+2）、全所定項目の**完全検証0**。技概要未照合 96件、数値一部も未照合 102件。完全検証は最新国際版実機・全5レーンの資料・個別動画・公開画面の検証などを含む別基準。
- **保存・再取得**：[Hou Yi 98a1463](https://github.com/zmew/kyavet-site/commit/98a14638fbe644e6651469adcd49d9e541a53f7d)、[Luban No.7 038ad09](https://github.com/zmew/kyavet-site/commit/038ad09560eb3e9aa563c5d1e73a030883d266f2)。いずれも保存後GitHubから再取得し全文一致を確認。**変更対象は`hok/index.html`とこの台帳に限定し、MLBB版は変更していない**。
- **公開・ブラウザ動作（2026-11-23）**：最終HTMLの保存・GitHub Contents API再取得・全文一致は成功し、JSON 120件、ID/英語名重複0、技能概要24件、技能Lv数値あり18件、JavaScript構文検査は成功。ホームの表示日を11/23に更新し、比較欄の値が無いヒーローで空欄を表示しない修正を適用した（[UI修正 a4ce655](https://github.com/zmew/kyavet-site/commit/a4ce6558eb59bc0c4a6d8a734faa885e65433847)）。既存のスマホ用CSSとHTML details要素を残したが、**スマホ実機操作は未検証**。公開URL https://kyavet.com/hok/ はWeb経由で取得できず、コンテナ環境もDNS解決不能。GitHub Actions画面はブラウザ取得不可で、**Pagesデプロイ成否と公開反映は未確認**。公開・到達確認が完了したとは扱わない。

## 2026-11-22：Farmレーンの孫尚香・マルコ・ポーロを資料照合

- **対象**：既存の孫尚香（Lady Sun、ID 62）とマルコ・ポーロ（Marco Polo、ID 79）。両者は追加ヒーローではなく既存の候補を更新。パッシブ、S1/S2/ULT、日本語技名、定性的な役割・コンボ・対策、Lv別の記載済み技能値、Farm適性、2026-08-28時点のPopularビルド、出典と検証日を登録した。**5レーンの未資料部分は未検証**、個別公式スキル動画は未登録。
- **孫尚香**：[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/sun-shangxiang)・[英語](https://hub-game.com/hok/en/heroes/sun-shangxiang)を2026-11-22照合。S1のCD Lv1～6 **5/4.9/4.8/4.7/4.6/4.5秒**、S2のCD **7.5/7.2/6.9/6.6/6.3/6秒**、ULTのCD **25/20/15秒**と基礎ダメージを照合。パッシブは[10/21調整](https://hub-game.com/hok/en/patches/2026-10-21)後の通常攻撃命中時「S1のCD10%短縮」。**10%の計算対象は未確認**。S2の対ミニオン追加ダメージは直接確認できたLv1基礎240と追加物攻72%にとどめ、中間Lvを補間していない。7/2の[スキル比率調整](https://hub-game.com/hok/en/heroes/sun-shangxiang)も反映。タワーへのスキル適用・単独破壊速度・大型ボス単独討伐速度は**未実測**。
- **マルコ・ポーロ**：[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/marco-polo)・[英語](https://hub-game.com/hok/en/heroes/marco-polo)を2026-11-22照合。パッシブ10スタック、防御破壊中の追加確定ダメージ（ヒーローLv1基礎100/Lv15基礎200の端点）、S1の弾丸数5～10とエネルギー消費75～45、S2の近接時移速15～30%、ULTのCD50/45/40秒とLv別弾数を記録。**S1/S2の表示CDは5秒だが個別Lv表がないためLv別CDは補間しない**。ボス・タワーへのダメージは未実測。
- **出典の鮮度**：技・数値はHoK Hubがゲーム内説明を書き起こした非公式資料。ロスターと採用レーンの統計はゲーム内HoK Campの**2026-11-06取得分**。装備・アルカナ・スペルは**2026-08-28のPopular表示**で、11月現在の最適解としては扱わない。相性・コンボは非公式サイトによる技能ベースの定性的提案であり公式対面別勝率ではない。
- **パッチ区分**：[11/17本番調整一覧](https://hub-game.com/hok/en/patches)の変更9ヒーローに今回の2名は含まれない。しかし11/17以降の未公表変更まで否定できない。[公式11/20 Test Server Update](https://www.honorofkings.com/global-en/news-detail.html?content_id=b7e968caa7a87a4fd4ab4a5a931441ceb7d3&father_content_id=b7e968caa7a87a4fd4ab4a5a931441ceb7d3&sid=576)は**テストサーバー**の告知で、本番国際版のバランス更新とは混同しない。公式本文は動的表示のため数値検証には未使用。
- **ロスター再照合**：[公式国際版ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)を2026-11-22取得したが静的テキストはヘッダー等のみで、完全な一覧は取得不可。候補は**120エントリ、Flowborn5形態を個別に数える**。国際版公式確定人数、未実装・試用のみの判定はなお未完了。**未確認ヒーローを創作・追加しない**。
- **更新前後の整合性**：ID/英語名の完全一致重複0、候補数120。技概要の外部資料照合 **22/120**（前回20→+2）、技能Lv別数値・CD等を**一部以上**資料照合 **16/120**（前回14→+2）。概要未照合 **98**、Lv別数値が一部も未照合 **104**、所定全項目の**完全検証0**。これは「全スキル全Lvが完成した16体」を意味しない。
- **GitHub保存**：[孫尚香 bf9aa66](https://github.com/zmew/kyavet-site/commit/bf9aa66d86f4c55e8db715e537d8f9aa8e8a988a)、[マルコ・ポーロ 10e4abc](https://github.com/zmew/kyavet-site/commit/10e4abcefde2adfcc119c1e7a2134be72c9476c0)、[未裏付け数値の訂正 1c69fde](https://github.com/zmew/kyavet-site/commit/1c69fde3efea0ed9026486895e63038a23704340)。各更新後にGitHub Contents APIで同一ファイルを再取得し、全文一致を確認。今回の変更対象は`hok/index.html`と本台帳のみで、旧MLBB版は変更しない。
- **公開検証**：`https://kyavet.com/hok/` の直接Web取得は2026-11-22にも失敗。GitHub Pages Actionsは別途確認し、デプロイ結果と実際の画面到達を区別する。スマホ実機・折りたたみ操作は未確認。

## 2026-11-21：孫策・典韋の技能照合／中国版期間限定試用と国際版名簿を区別

- **対象**：孫策（Sun Ce、ID 99、Clash）と典韋（Dian Wei、ID 27、Jungle）。既存候補の2エントリへ日本語名・役割・パッシブ・S1/S2/ULT・参考コンボ・得意行動と対策・5レーン適性の判定可能な部分・Lv別CD/基礎値・旧Popular装備セット2本ずつ・アルカナ・スペル・資料日を追記。推測のレーン適性、公式動画、対面勝率は登録していない。
- **孫策**：[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/sun-ce)と[英語](https://hub-game.com/hok/en/heroes/sun-ce)を2026-11-21閲覧。パッシブのLv1/15端点とS1/S2/ULTの全スキルLv別CD・基礎値を確認。[2026-10-21調整](https://hub-game.com/hok/en/patches)により、S1の突進基礎140→280・物攻55%、範囲280→560・物攻110%、S2の基礎200→400・物攻90%で記録。日本語技名を「荒れ狂う潮／波風裂斬／大津波／いざ出航！」と資料照合。**船の操縦力と集団戦起点**は確認できるが、単独タワー最速・大型ボス高速処理は検証していない。
- **典韋**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/dian-wei)を2026-11-21閲覧し、全技とスキルLv別CD・基礎値を照合。[日本語版](https://hub-game.com/hok/ja/heroes/dian-wei)の技名「激怒／紅眼／暴走／飢血」を採用。S2命中で攻撃速度200%増、通常攻撃ライフスティール20〜40%と基礎回復30〜60を得て、ULT命中後5秒間は対象最大HP2%の追加確定ダメージを与える。**ジャングル周回や大型オブジェクトへの適性**と、建造物を短時間で破壊する性能は別の評価軸。ボス取得の実測速度は未確認。
- **パッチ確認**：[HoK Hubの2026-11-17パッチ一覧](https://hub-game.com/hok/en/patches)に今回の2ヒーローは含まれないが、未公表の修正や国際版実機との不一致まで否定するものではない。公式ゲーム内の全レベル・装備最新性は**未実機検証**。
- **装備等の鮮度**：2ヒーローとも[HoK Hub](https://hub-game.com/hok/en/heroes)が2026-08-28に取得したゲーム内Popularタブを「当時の参考セット」として掲載。最新パッチの最適解や推奨順位とは呼ばない。相性はサイト独自の定性的推論であり公式対面別勝率ではない。**個別の確認済み公式スキル動画は未登録**。
- **新たなロスター調査**：[国際版公式ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)は2026-11-21時点でも動的読み込みにより一覧の完全取得不可。[Level Infinite公式2026-11-18発表](https://press.levelinfinite.com/en/Honor-of-Kings-Celebrates-The-Grand-Hero-Fiesta-with-the-Unveiling-of-)でButterflyの11/17刷新を再確認し、既存エントリと重複計上しない。[Liquipediaの中国サーバーの試用欄](https://liquipedia.net/honorofkings/Portal:Heroes)には11/17〜12/17のAoV由来9ヒーロー（Annette / Aoi / Capheny / Florentino / Liliana / Lorion / Thorne / Veres / Zip）がある。ただし**中国版の期間限定試用情報**であって国際版正式実装の根拠ではない。候補にないAoi/Capheny/Liliana/Thorne/Veres/Zipの6名を根拠なく国際版エントリに追加しない。
- **再取得前のローカル整合**：候補120エントリ（Flowborn5形態を個別に数える）、ID/英語名完全一致重複0。技概要の資料照合は**20/120**（前回18→+2）、Lv別数値・CDが一部以上照合は**14/120**（前回12→+2）。概要未照合100、Lv別数値が一部も未照合106、完全検証0。全5レーン・最新ビルド・公式動画・実機・公式人数との差分は未了。
- **公開検証**：2026-11-21のWeb直接取得では `https://kyavet.com/hok/` が取得失敗。GitHubのファイル保存と公開サイトの到達は別項目で扱う。Pages Actionsとスマホ実機/折りたたみ操作は未確認。MLBB側ファイルは変更していない。

## 2026-11-20：李信の形態別資料整理／劉禅の攻城技能数値照合

- **対象と目的**：ソロでのタワー攻略に関連する李信（Li Xin、ID 67、Clash）と劉禅（Liu Shan、ID 72、Roam）を優先。両者とも既存エントリを上書きし重複追加なし。過去のMLBB版は変更していない。
- **李信の確認範囲**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/li-xin)（2026-11-20閲覧）で基本形態パッシブ、S1、S2、光／闇への覚醒、エネルギーの増減、各形態の主要な行動を照合。**基本形態S1/S2だけ**のLv別CD・基礎ダメージを表に載せた。光／闇形態の全技Lv値はページの静的取得では足りないため**未検証**と明示。
- **李信のパッチ**：[2026-06-17形態改修](https://hub-game.com/hok/en/patches/2026-06-17)と[2026-08-27数値調整](https://hub-game.com/hok/en/patches/2026-08-27)を参照。闇形態の攻撃速度上昇45〜90%は2秒で減衰し、S2 CD Lv1は7.5秒。光Searing Edgeの8/27調整後Lv1ダメージは250＋追加物攻85%（レベルごと基礎+125）。**2026-11-20の実機で全数値を再確認した意味ではない**。形態別のスキル枠、未確認Lv別表、公式個別動画は保留。
- **劉禅の確認範囲**：[HoK Hub英語](https://hub-game.com/hok/en/heroes/liu-shan)（2026-11-20閲覧）からパッシブの建造物ダメージ・1.2秒妨害と回復、S1/S2/ULTのLv別CD・基礎数値、シールド、移速、減速を照合。パッシブの回復値はヒーローLv1=280、Lv15=672のみ転記し、中間Lv値を補間しない。[日本語版](https://hub-game.com/hok/ja/heroes/liu-shan)と[Gamerch](https://gamerch.com/honorofkings/945305)を名称に用いた。**ロームで単独タワー最速・大型ボスを単独高速処理できるとは断定しない**。
- **装備等の鮮度**：両ヒーローの装備・アルカナ・スペルは資料にある**2026-08-28時点のPopularタブ参照**。現行ランク環境での最適性未検証。対面・連携はHoK Hubの定性的見解であり、公式対面別勝率ではない。公式の個別スキル実演動画は確認できず**未登録**。
- **2026-11-17最新パッチとの整合**：[公式日本語ニュース一覧](https://www.honorofkings.com/jp/news-list.html)を2026-11-20に再確認。11月17日調整対象9件に李信・劉禅は含まれない。ただしその後の個別のサイレント修正・実機相違を否定できない。
- **ロスター状況**：候補**120件**、Flowborn別形態**5件**、英語名・ID完全一致重複**0**。最新国際版公式ポータルの全員一覧を網羅的に抽出できず、公式人数・期間限定実装との差分は引き続き未確定（一覧の**118人**という外部資料もあり）。
- **再取得後の進捗**：技概要**18/120**（前回17→+1、李信）、Lv別数値・CDの**一部以上**を資料照合**12/120**（前回10→+2、李信の基本形態と劉禅）。**全スキル全Lvの完了件数ではない**。概要未照合102、数値が一部も未照合108、**全所定項目完全検証0**。劉禅は以前から技概要を登録済みであり新規概要の加算対象ではない。
- **GitHub保存**：[劉禅 dd2c785](https://github.com/zmew/kyavet-site/commit/dd2c785fe9b86726a2125190490d66c4d3382884)、[李信 ecf7a61](https://github.com/zmew/kyavet-site/commit/ecf7a61a153adefa497eca549266690fbb7bc0fc)。どちらも**GitHub Contents APIで保存後に再取得し全文一致を確認**。変更対象は`hok/index.html`とこの台帳のみ。
- **公開検証**：劉禅コミットの[Pages run](https://github.com/zmew/kyavet-site/actions/runs/44636046233)は成功。李信コミットの[Pages run](https://github.com/zmew/kyavet-site/actions/runs/44636237175)は照合時点では進行中。公開`https://kyavet.com/hok/` はWeb直接取得失敗。スマホ実機・折りたたみ操作も**未確認**。デプロイ成功と表示検証を混同しない。

## 2026-11-19：韓信・子龍の技能照合／イージスの最新パッチ反映

- **対象**：韓信（Han Xin、ID 53、Jungle）、子龍（Zilong、ID 119、Jungle）を資料照合し、既存のイージス（Dunshan、ID 33、Roam）の2026-11-17パッチ変更を修正。既存エントリを更新し、重複キャラは追加しなかった。
- **韓信**：[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/han-xin)、[英語](https://hub-game.com/hok/en/heroes/han-xin)（2026-11-19閲覧）でパッシブ・S1/S2/ULT、各スキルLv別の基礎値とCD、技能相互作用、コンボ、Jungle、装備・アルカナ・スマイトを照合。**11月17日のULT強化**は[パッチ一覧](https://hub-game.com/hok/en/patches)を優先し、古い個別スキル表の250/375/500＋追加物攻65%を**270/405/540＋追加物攻85%**へ上書きした（各ヒット）。Hero Lv別パッシブ中間値は未確認のため掲載しない。
- **子龍**：[HoK Hub英語のZilongページ](https://hub-game.com/hok/en/heroes/zhao-yun)（内部URL末尾は zhao-yun、ヒーロー名はZilong）からパッシブ、S1/S2/ULT、各スキルLv別CD・基礎値、回復・減衰、Jungle戦術、装備・アルカナ・スマイト、対策を照合。[2026-07-30仕様変更](https://hub-game.com/hok/en/patches/2026-07-30)および[2026-10-21弱体化](https://hub-game.com/hok/en/patches/2026-10-21)を確認し、S2の基本ダメージを180〜360、ULTを480/720/960（追加物攻145%）で記載。5連突きの**段階減衰**を明記し、5倍して総ダメージとはみなさない。
- **イージス**：11/16時点の旧S1味方合体シールド900〜1800＋追加HP18%を、[11/17調整履歴](https://hub-game.com/hok/en/patches)に基づいて**1000〜2000＋追加HP19%**へ変更。砲台化タワーシールドと混同しない。他の数値の最新実機照合は未了。
- **公式の更新との整合**：[公式11/17サーバー更新告知](https://www.honorofkings.com/global-en/news-detail.html?content_id=4b6a7aa4a8b1ea4e09a9384a18521670f76f&father_content_id=4b6a7aa4a8b1ea4e09a9384a18521670f76f&sid=576)は動的本文が読めないため、技数値の独立した裏付けとしては扱わない。[Level Infinite公式11/18発表](https://press.levelinfinite.com/en/Honor-of-Kings-Celebrates-The-Grand-Hero-Fiesta-with-the-Unveiling-of-)で11/17のButterfly刷新と国際版・中国版・AoV連携を確認。Butterflyは既存ID 15で**新規追加しない**。11/17の対象9件はすべて候補に収録済みだが、他7件の技能変更の個別照合は未完了。
- **検証状況**：候補**120エントリ**（Flowbornの5形態を含む）、技概要**17/120**（前回15→+2）、Lv別数値・CD資料照合**10/120**（前回8→+2）、完全検証**0件**。概要未照合103件、数値未照合110件。英語名とIDの完全一致重複は0件。外部DBと国際版公式の総数差は未解消。
- **資料の鮮度と区分**：参考ビルドは2026-08-28取得、HoK Camp統計は2026-11-06時点（11/17変更前）。**現環境最適と断定しない**。公式の技能実演動画は2体とも未発見につき登録しない。ソロ攻城速度やオブジェクト討伐秒数、全5レーン採用率・対面勝率、国際版最新実機は未検証。
- **保存コミット**：[韓信 e78c8cf](https://github.com/zmew/kyavet-site/commit/e78c8cf8dae6b93bbf60a36556530aafdfa37bc8)、[子龍 d41fa89](https://github.com/zmew/kyavet-site/commit/d41fa892213db95aa925f50c0392008d13ae6640)、[イージス修正 00e29e3](https://github.com/zmew/kyavet-site/commit/00e29e3c3240c5fcc6b44180c836737c5b7ee455)。公開アクセス・GitHub Pages・スマホ実機・折りたたみ動作は別工程で検証し、未確認を成功と扱わない。

## 2026-11-18：大司命・バイロンの技能・数値照合

- **対象ヒーロー**：大司命（Augran、ID 12、Jungle）とバイロン（Biron、ID 14、Clash）。既存エントリへ更新し、同一ヒーローの重複追加を行わなかった。大司命は「ダイシメイ」、バイロンは「狂鉄」の検索別名を登録。
- **大司命**：[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/da-siming)・[英語](https://hub-game.com/hok/en/heroes/da-siming)（2026-11-18閲覧）からパッシブ、S1/S2/ULT、Lv別CD/基礎値、2つのコンボ、オブジェクト戦に関する記述、ジャングル適性、参考装備・アルカナ・スマイト、定性的な相性を照合。2026-06-17調整後のS2回復値も参照。日本語資料のモンスター斬殺説明にある「750～1500%」は英語資料に従って**モンスター残HP750〜1500**と区別し、ヒーロー残HP10%条件と混同しない。本人の最新国際版実機検証は未実施。
- **バイロン**：[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/biron)・[英語](https://hub-game.com/hok/en/heroes/biron)（2026-11-18閲覧）でパッシブ、S1/S2/ULT、Lv別CD・基礎値、コンボ、Clash適性、参考装備・アルカナ・フラッシュ、定性的な対策を照合。[2026-11-05パッチ](https://hub-game.com/hok/en/patches/2026-11-05)のS2基礎値変更 **150→270（Lv1）** と追加物理攻撃倍率変更を反映。ULTの強化シールドはLv1の**1450**のみ記述し、Lv2/3の未確認数値を**推算して表に載せない**。実機とその後の変更は未検証。
- **ビルドの古さ**：両キャラの参考装備・アルカナ・スペルは参照サイトに記載された**2026-08-28取得**のゲーム内人気セットに基づく。2026-11-18時点の最適構成・実機適合性は**未保証**。個別の**公式スキル解説動画は見つけていないため未登録**（リンクを創作しない）。
- **直近パッチ**：[HoK Hub日本語トップ](https://hub-game.com/hok/ja)（2026-11-18閲覧）には2026-11-17更新で**9体調整**の表示がある。統計の基準日は2026-11-06であり、調整対象は調整前の数値。今回の2体はその9体の対象として掲示されていないが、公式パッチ全件のゲーム内照合は未完了。
- **最新ロスター調査**：[国際版公式ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)と[スペイン語版](https://world.honorofkings.com/ipworld/es/champion.html)は2026-11-18閲覧で動的UIの内容を完全に抽出できず、確定総数・欠落・期間限定参加の完全照合は**未完了**。120は引き続き5形態のFlowbornを含む**候補エントリ数**であって、公式実装120人の断定ではない。
- **進捗（GitHub上の実データ再集計）**：候補**120件**、英語名・ID完全一致重複**0**、Flowborn形態**5**。技概要の資料照合**15/120（今回+2）**、スキルLv別数値/CDの資料照合**8/120（今回+2）**。全所定項目・最新パッチ・全5レーン・公式動画・公開ページを含む**完全検証0件**。技概要残105件、数値残112件。
- **検証の制約**：資料照合と国際版最新実機検証は別扱い。現時点で全キャラの公式スキル動画・公式対面勝率・最新適正装備などの検証は未完了。GitHub上の保存・再取得は成功しても、Pages公開・スマホ表示・折りたたみ実機動作は別工程で判定する。

## 2026-11-17：ミレディ・孔子の照合／現状の明確化

- **対象ヒーロー**：ミレディ（Milady、ID 84）と孔子（Fuzi、ID 45）。日本語名「孔子」は[日本語非公式人物Wiki](https://gamerch.com/honorofkings/929282)・[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/laozi)で照合。「老夫子」は検索別名として登録し、既存のFuziに名寄せ。
- **ミレディ**：[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/milady)と英語の両資料（2026-11-17閲覧）でパッシブ・全3技・スキルLv別CD・基礎値・コンボ・攻城特性・Mid適性・対面の定性的考察を照合。ロボットによるタワー攻撃はダメージ75%、ULTは建造物へ直接使用可能。装備/アルカナ/スペルは**2026-08-28取得**の参考セットで、最新パッチでの推奨と断定しない。
- **孔子**：[HoK Hub日本語](https://hub-game.com/hok/ja/heroes/laozi)・[英語](https://hub-game.com/hok/en/heroes/laozi)の技とLv別数値を照合（2026-11-17閲覧）。**2026-11-05**調整のパッシブ基礎80〜160→65〜130、追加物攻倍率28%→23%、ULT基礎600/900/1200→500/750/1000、倍率200%→185%を反映。装備/アルカナ/スペルは2026-08-28取得の参考セット。1v1・サイド圧力は定性的解説であり、単独攻城の実機タイム計測ではない。
- **ロスター追加確認**：[公式英語ヒーローポータル](https://world.honorofkings.com/ipworld/en/m/champion.html)でMilady/Fuziを確認。一方、英語ページでは王維までが最新表示で、[公式スペイン語ポータル](https://world.honorofkings.com/ipworld/es/champion.html)にはDunshanが掲載される。**公式サイトの言語版に掲載タイミング差があるため、その時点の静的文字列だけでは正式な国際版全実装数を確定できない。** [日本公式プレスのイージス発表](https://press.levelinfinite.com/ja-JP/-MOBA-Honor-of-Kings-)は別途参照。
- **外部リスト間の差異**：HoK Hubの120件（元流の子5形態）とは別に、[日本語非公式人物Wiki](https://gamerch.com/honorofkings/926948)は2026-10-31更新時点で「グローバル版118体」と記載。名寄せ・常時実装・一時試用（特にAoV由来のAnnette/Lorion/Florentino）を全キャラ単位で再照合するまで**確定数は保留**。
- **進捗を実ファイルから再集計**：120候補エントリ、ID重複0、英語名完全一致重複0、Flowborn形態5。**技概要13/120（今回+2）、Lv別数値6/120（今回+2）、全所定項目の完全検証0**。技概要未照合107、Lv別数値未照合114。レーン/ビルド/動画は全項目の最新版実機照合が未完了。
- **検証区分**：すべて外部資料による照合で、2026-11-17当日の実機照合は未実施。パッシブのヒーローLv2〜14など資料にない値は補間しない。両キャラとも**個別の公式スキル実演動画は未登録**。
- **公開確認の制約**：GitHub Contents APIによる保存・再取得は実施したが、公開URL `https://kyavet.com/hok/` はWeb取得エラー。GitHub Actions画面も取得エラーで、**Pagesデプロイ成功・公開ページの動作確認・スマホ実機確認は未判定**。GitHub上の保存と公開検証は混同しない。

## 2026-11-16：公式名寄せ・進捗

- **元流の子（Flowborn）**：2026-09-23の英語公式プレスで5クラスが一体のシリーズとして扱われることを確認。5エントリを個別人数と誤認しない。[公式](https://press.levelinfinite.com/en-US/HONOR-OF-KINGS-SEPTEMBER-UPDATE-INTRODUCES-NEW-HEROES-AND-HONOR-ROYALE)
- **王維 / Wang Wei**：2026-10-08登場と公式発表。120件の候補に既に含まれ、別エントリ追加の必要なし。[公式](https://press.levelinfinite.com/ja-JP/MOBA-Honor-of-Kings-3)
- **イージス = Dunshan（盾山）**：日本公式2026-10-21発表の新タンク／サポートと、Liquipediaの同日Dunshanグローバル実装を照合。既存のDunshanを日本語名「イージス」で表示・検索対応し、二重追加しない。[日本公式](https://press.levelinfinite.com/ja-JP/-MOBA-Honor-of-Kings-)／[Liquipedia](https://liquipedia.net/honorofkings/Dunshan)
- **日本語名検索**：弈星/Yixingの別表記「棋星」、王維/Wang Wei、元流の子/Flowborn（5クラス）を検索対象に追加。別名として扱い、ヒーロー件数を増やさない。

### 攻略データの進捗

- 候補エントリ：**120**（Flowbornは5エントリ）、英語名の完全一致重複 **0**（改めて一覧検査）。
- 個別スキル概要の資料照合：**11/120**。前回9件、今回周瑜とイージスを追加。
- レベル別数値（スキルCD・基礎値）の資料照合：**4/120**。前回2件、今回周瑜とイージスを追加。
- 完全検証済み：**0件**。全5レーン・実機・最新パッチ・公式スキル動画・公開ページの検証が未完了。
- 周瑜：HoK Hubのスキル・レベル別数値を2026-11-16閲覧。装備参照は2026-08-28付。確認できた非公式スキル映像は非公式と明示。
- イージス：公式の実装発表を参照しDunshanとして技・数値・相性を照合。装備・アルカナ・スペルは根拠不足で未検証。公式スキンCGは技解説とは明確に区別。
- [2026-11-05調整記事](https://hub-game.com/hok/ja/patches/2026-11-05)を確認。技概要の外部資料照合は、国際版ゲーム内で全数値を実測したことを意味しない。

## 今後の優先課題

- 公式の国際版収録名簿を動的データも含めて比較し、差分・未実装／試用のみを確定させる。
- 技一覧に加え、レベル別CD・効果数値・係数の個別出典と、資料の取得日／パッチ適用時点を保持する。
- 古い装備構成と最新環境を混同せず、HoK Campの取得日を明示する。
- 実際に内容が一致する公式のスキル動画・解説動画だけを個別登録する。YouTube検索結果リンクは「検証済み動画」ではない。
- `hok/index.html` のスマホ表示、折りたたみ、アクセシビリティ、公開URL・キャッシュの動作確認を継続する。

過去のMLBB版はこの取り組みで編集しない。
