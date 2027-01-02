# Awesome VTuber Resources

[English](README.md) · **日本語**

VTuber活動に役立つツール、チュートリアル、検索サービス、クリエイター向けリソースをまとめたリンク集です。モデル制作、トラッキング、配信の準備から、作品を手がけたクリエイターを探すところまで、目的に合う入口を紹介します。

## はじめに

- **モデルを作りたい：** [モデル制作](#モデル制作)と[学習リソース](#学習リソース)から始めましょう。
- **配信を始めたい：** [トラッキングと配信](#トラッキングと配信)で、モデルに対応するアプリを探しましょう。
- **制作を依頼したい・素材を探したい：** [制作依頼・素材・利用条件](#制作依頼素材利用条件)を確認してください。
- **VTuberや制作実績を知りたい：** [VTuber検索と公開クレジット](#vtuber検索と公開クレジット)を参照してください。
- **連携機能を開発したい：** [開発者向けリソース](#開発者向けリソース)を確認してください。

言語表記はリンク先のサイトやドキュメントの言語を示します。アプリの全機能がその言語に対応していることを保証するものではありません。対応環境、料金、利用条件の最新情報は公式サイトで確認してください。

## 目次

- [モデル制作](#モデル制作)
- [トラッキングと配信](#トラッキングと配信)
- [学習リソース](#学習リソース)
- [制作依頼・素材・利用条件](#制作依頼素材利用条件)
- [VTuber検索と公開クレジット](#vtuber検索と公開クレジット)
- [開発者向けリソース](#開発者向けリソース)
- [掲載方針と追加・修正の提案](#掲載方針と追加修正の提案)

## モデル制作

- [Live2D Cubism](https://www.live2d.com/) — イラストをもとに2Dモデルを制作し、動きを付けるためのソフトウェア。イラストレーターやLive2Dモデラーの制作の入口に。**サイト：英語・日本語。**
- [VRoid Studio](https://vroid.com/studio) — 人型の3Dキャラクターを制作し、対応アプリで使えるVRMモデルとして書き出せるツール。**サイト：英語・日本語。**
- [Inochi Creator](https://github.com/Inochi2D/inochi-creator) — レイヤー分けした2Dイラストに動きを付け、VTuber活動などのリアルタイム用途に使うInochi2D形式のモデルを制作するエディター。ソースコードは[BSD-2-Clauseライセンス](https://github.com/Inochi2D/inochi-creator/blob/v0_8/LICENSE)で公開されていますが、ブランド素材には別の制限があることがリポジトリに明記されています。**リポジトリ：英語。**
- [Ayatsuri2D](https://ayatsuri-2d.org/) — Windows・macOS・Linux向けの無料の独立系2Dリギングエディター。レイヤー分けしたイラストを読み込み、デフォーマやウェイト付きボーンでメッシュに動きを付け、Cubism形式のモデルやプロジェクトを書き出せます。[書き出しガイド](https://ayatsuri-2d.org/docs/export/)では.moc3・.cmo3の出力に対応すると説明されています。Cubism Editorでのプロジェクト互換性は要確認です。[ライセンス](https://github.com/Ayatsuri2D/ayatsuri_2d/blob/v0.6.6/LICENSING.md)：エディターはGPL-3.0、ランタイム・形式・読み込み用クレートはMIT、C ABIはApache-2.0。第三者のイラストには別の権利が適用されます。**サイト・リポジトリ：英語。**
- [Krita](https://krita.org/ja/features/) — 2Dモデル制作向けにパーツを分けたレイヤー付き原画を作成し、PSDファイルを書き出すための描画ツール。[PSD形式の制限](https://docs.krita.org/en/general_concepts/file_formats/file_psd.html)を確認し、使用するモデリングツールで読み込みをテストしてください。KritaはLive2Dの[読み込み確認済み描画アプリ](https://docs.live2d.com/en/cubism-editor-manual/precautions-for-psd-data/)には含まれていません。**サイト：英語・日本語。リンク先の互換性資料：英語。**
- [Blender](https://github.com/blender/blender) — 独自アバターのモデリング、リギング、アニメーションに使える、無料・オープンソースの3D制作ソフトウェア。VRMの読み込み・書き出しには、別項目のVRM Add-on for Blenderを使い、Blenderのバージョンに合った導入手順を確認してください。Blender全体はGNU GPL v3で、個別ファイルには互換性のある別ライセンスが適用される場合があります。**公式リポジトリ：英語。**
- [VRM Add-on for Blender](https://github.com/saturday06/VRM-Addon-for-Blender) — BlenderでVRMアバターを読み込み・編集・書き出しし、HumanoidやMToonの設定を行えるアドオン。使用するBlenderのバージョンに合った導入手順を参照してください。**リポジトリ：英語・日本語。**

- [Ucupaint](https://extensions.blender.org/add-ons/ucupaint/) — Blenderでアバターのテクスチャをレイヤーやマスクで描画・管理し、チャンネルごとの画像をベイクして書き出しに使えるアドオン。Blender Extensions版はBlender 4.2以降に対応し、GPL-3.0-or-laterで公開されています。旧版Blenderでは対応するリリースを選んでください。**拡張機能ページ・ドキュメント：英語。**

- [Unity Asset Exporter](https://extractunitypackage.com/unitypackage-to-vrm) — Unityをインストールせず、.unitypackage内の人型アバターをVRM 1.0に変換する独立したブラウザツール。作者の説明ではパッケージを端末内で処理し、単一ファイルのダウンロードは無料です。無料の一括ZIP書き出しには回数制限があり、有料Proで解除できます。出力はMToonではなくPBRマテリアルを使用し、VRChatの物理設定は変換されません。モデルの変換・利用許諾を確認し、使用先のアプリで結果をテストしてください。**サイト・ガイド：英語。**

- [Riggle](https://riggle3d.com/ja/) — 人型の.glb・.fbx・.vrmモデル（リグの有無は問わない）やPNG/JPGのキャラクター画像から、リップシンク・まばたき・表情を備えたVRM 1.0アバターを作るブラウザサービス。ダウンロード前に表情のプレビューを確認できます。無料プランでは、既存の3Dモデルから変換したVRMを月1体ダウンロードできます。[画像からの3Dモデル生成](https://riggle3d.com/en/guides/ai-image-to-vrm-avatar/)には有料トークンが必要で、VRMのダウンロードにも別途トークンを消費します。有料のREST APIもあります。出力はVRM 1.0のみのため、使用するトラッキングアプリが対応しているか確認してください（VSeeFaceはVRM 0.xを読み込みます）。変換前にアップロードと改変の許諾を確認してください。Riggleでは[アップロードされたモデルや画像を保存します](https://app.riggle3d.com/legal/privacy/)。**サイト・ガイド：英語・日本語・韓国語。**
- [Tanglement Free Hair Cards](https://tanglement.ai/free-hair-cards/) — ヘアカード用の2048pxアトラス（PNGマップ6枚）と、肩までのウェーブヘアの.blendファイルを無料でダウンロードできます。ゲームやアバターなどの商用制作にも利用できますが、素材やヘアスタイル単体での再配布・販売は不可。同じページに有料アドオンがあります。**サイト：英語。**

- [Doodraw PNGtuber Maker](https://doodraw.com/pngtuber-maker/) — シンプルなPNGTuberアバターを作れる無料のブラウザツール。待機（口閉じ）・発話（口開き）・まばたき（任意）の各状態を、手描き・テキスト入力・PNG/JPG/WebP画像の読み込みで用意すると、線が手描き風に揺れるループアニメーションになります。ボタン長押しまたはマイク入力で口の動きをプレビューでき、veadotube mini向けの透過APNG・GIF、PNGTuber Plus向けのスプライトシートとしてダウンロードできます。アカウント登録は不要で透かしも入らず、画像は端末から送信されません。お絵描きアプリDoodrawの開発チームによるツールで、アプリ本体は有料機能のある別製品です。**サイト：英語。**

- [Almighty](https://almighty.you/ja/fbx-to-vrm) — FBX・[GLB](https://almighty.you/glb-to-vrm)・[PMX/PMD](https://almighty.you/pmx-to-vrm)のアバターをVRM 0.xまたは1.0に変換するブラウザツール。[VMDモーションからVRM Animationへの変換](https://almighty.you/vmd-to-vrma)も可能。提供元によると変換はローカルで行われ、モデル変換の無料ダウンロードは1日2件（無料アカウントで4件）です。元のシェーダーや物理演算は引き継がれず、有料の揺れもの生成は別機能です。変換の許諾や利用先アプリの互換性を確認してください。**サイト：英語・日本語ほか。**

- [Unmerge](https://unmerge.app/ja/character-to-layers) — 1枚のキャラクターイラストをAIで透過ラスターレイヤーに分離し、Live2DやSpine用にレイヤー付きPSD・PNG ZIPとして書き出すツール。隠れた部分は元データの復元ではなく生成されるため、リギング前に輪郭・レイヤー順・細部を確認してください。サンプルと基本ブラウザツールは無料ですが、持ち込み画像の分離にはアカウントとクレジットが必要です。[プライバシーポリシー](https://unmerge.app/privacy)では、画像は外部AI提供元に送信され、アップロードしたプロジェクトは削除まで保存されます。アップロード・改変の許諾を得た素材のみ使用してください。**サイト・ガイド：英語・日本語・スペイン語・アラビア語。**

## トラッキングと配信

導入前に、モデルの形式と使用するトラッキング機器がアプリの要件に合っているか確認してください。

- [VTube Studio](https://denchisoft.com/) — フェイストラッキングでLive2Dモデルを動かし、表情や小物、シーン内の動作を制御するアプリ。[公式ドキュメント・APIリポジトリ](https://github.com/DenchiSoft/VTubeStudio)はプラグイン開発にも利用できますが、アプリ本体のソースコードではありません。**サイト：英語。**
  - [ARVTubeLink](https://github.com/Kalyn-Voris/ARVTubeLink) — スマートフォンで取得した表情と頭の動きを、同じローカルネットワーク上のPC版 VTube Studio に送信するサードパーティー製アプリ。Android 12 以降または HarmonyOS 3.x 以降、Huawei AR Engine の顔トラッキングに対応する端末、VTube Studio のプラグインAPIの有効化が必要です。[ライセンス](https://github.com/Kalyn-Voris/ARVTubeLink/blob/main/LICENSE-ADDITIONAL.md) では、個人が自分のアバターを使ったコンテンツを収益化できます。企業の商用利用には別途許諾が必要です。**リポジトリ・導入ガイド：中国語。**
- [VSeeFace](https://www.vseeface.icu/) — 64ビットWindowsでフェイストラッキングによりVRM 0アバターを動かし、VMC経由でトラッキングデータを送受信するアプリ。VRM 1.0は非対応で、追加の手のトラッキングにはLeap Motion機器が必要です。**サイト：英語。**
- [VIDX3D](https://booth.pm/ja/items/9190545) — Virtual Indexによる、VRM 0.x・1.0アバターに対応した無料のWebカメラトラッキングツール。WindowsまたはmacOSのChrome・EdgeでダウンロードしたHTMLファイルを開き、OBSのブラウザーソースに追加できます。表示を遅らせて、ボイスチェンジャーで遅延した音声にアバターの動きを合わせられます。商用利用は可能で、改変と再配布は禁止です。**配布ページ：英語・日本語。**
- [Warudo](https://www.warudo.app/) — アバター、背景、小物、インタラクションを組み合わせて3D VTuberの配信シーンを構築するアプリ。初期設定と対応トラッキング方式は[公式ハンドブック](https://docs.warudo.app/jp/docs)を参照してください。**ハンドブック：英語・日本語。**
- [veadotube mini](https://veado.tube/) — マイク入力に反応する画像でPNGTuberアバターを作り、まばたきや表情の切り替えを設定できるアプリ。[公式の使い方ガイド](https://veado.tube/docs/usage/mini/)と[OBSへの取り込みガイド](https://veado.tube/docs/usage/obs/)も参照してください。**サイト・ドキュメント：英語。**
- [EmoteMaker PNGTuber Maker](https://emotemaker.app/pngtuber-maker/) — 2〜4枚の透過PNGの位置合わせ、マイク入力に反応するバウンスの確認、veadotube miniで手動設定するためのPNGと手順書の書き出しができる無料のブラウザツール。作者によると処理はローカルで行われ、まばたき画像がない場合は対応する画像が複製されます。**サイト：英語。**
- [PNGTuber Software](https://pngtubersoftware.com/) — 1〜4状態のPNGやレイヤー分けした2.5Dアバターをマイク入力で動かすブラウザベースのスタジオ。[OBS Sync Rooms](https://pngtubersoftware.com/obs-pngtuber-setup)、対応デスクトップブラウザでの[透過WebM録画](https://pngtubersoftware.com/pngtuber-transparent-webm-export)に対応。ローカルスタジオはアカウント不要・無料で、マイク音声は端末内で処理されますが、Sync Roomに明示的にアップロードした画像や状態更新はサービス側を経由します。自作・持ち込み素材は個別の商用利用権が必要で、無料試用のAI生成素材は[利用規約](https://pngtubersoftware.com/terms)上、非商用の個人利用に限られます。**サイト・ガイド：英語。**
- [nizima LIVE](https://nizimalive.com/) — Webカメラや連携するiPhone用トラッカーでLive2Dモデルを動かす、Live2D社のトラッキングアプリ。パラメータ調整やコラボ機能も備えています。マーケットプレイスのnizimaとは別のサービスです。**サイト：英語・日本語。**
- [Cursor for Live2D](https://store.steampowered.com/app/4956950/Cursor_for_Live2D/?l=japanese) — Bluebearry Studioによる64ビット版Windows 10/11向けの有料アプリ。マウスに追従するLive2Dモデルをお絵描き配信や解説動画に使えます。バックグラウンドモードでは作業画面にモデルを表示せず、OBSのウィンドウキャプチャで透過して取り込めます。[公式マニュアル](https://bluebearrywork.github.io/Cursor-for-Live2D-Manual/?lang=ja)には編集可能な`.cmo3`、`.can3`、PSDのサンプルが付属します。配信前にモデルと取り込み設定を確認してください。**製品ページ：英語・日本語。マニュアル：英語・日本語・中国語。**
- [OBS Studio](https://obsproject.com/) — アバターアプリの映像とゲーム画面、音声、オーバーレイを組み合わせ、ライブ配信や録画を行うソフトウェア。[VTube Studioのガイド](https://github.com/DenchiSoft/VTubeStudio/wiki/Recording-Streaming-with-OBS)など、使用するアバターアプリの取り込み手順を参照してください。**サイト：英語・日本語ほか。リンク先ガイド：英語。**
- [LocalVocal](https://github.com/royshil/obs-localvocal) — Roy ShilkrotによるOBSプラグイン。Whisperで音声をローカル文字起こしし、テキストソースで字幕を表示したり、TXT/SRTに保存したりできます。Windows・macOS・Linux向けの[ビルド](https://github.com/royshil/obs-localvocal/releases)があり、環境に合うものを選び、配信前に字幕の精度と遅延を確認してください。コードはGPL-2.0-or-laterで、各モデルのライセンスは別途確認が必要です。任意のクラウド翻訳では選択したサービスにテキストを送信します。**リポジトリ・リリースノート：英語。**
- [わんコメ（OneComme）](https://onecomme.com/) — 複数の配信サイトのコメントをまとめて取得し、読み上げ、コメント表示、参加型配信の順番管理を行えるアプリ。[公式ドキュメント](https://onecomme.com/docs/about/)と[利用規約](https://onecomme.com/terms/)を参照してください。無料版は原則クレジット表記が必要で、例外もあります。一部機能・テンプレートは有料です。**リンク先サイト・ドキュメント：日本語。**
- [VNyan](https://suvidriel.itch.io/vnyan) — VRM、VRM 1.0、VSFAvatarモデルを使えるWindows向けVTuberアプリ。ノードグラフで視聴者とのインタラクションを組み、OBSのイベントとも連携できます。**製品ページ：英語。**
- [VDO.Ninja](https://vdo.ninja/) — 遠隔のコラボ相手の映像と音声をOBSへ取り込むサービス。VTuberのアバター映像には、同プロジェクトの追加Windowsアプリ[Game Capture](https://github.com/steveseguin/game-capture/blob/main/docs/windows-guide.md)でVTube StudioやVSeeFaceなどのSpout2出力をVDO.Ninja経由で送れます。[OBSのブラウザーソースで透過表示する](https://steveseguin.github.io/game-capture/transparency-guide/)には、透過対応のSpout2出力を用意し、Windows版Game Capture 0.2.68以降でH.264ブラウザーアルファを有効にして、VDO.Ninja v31.5以降のビューアーを使います。この方法ではOBSプラグインは不要です。**サイト・ドキュメント：英語。**
- [Stream Gear Mixer](https://booth.pm/ja/items/8177399) — NoroStudioによるWindows用の無料歌枠ミキサー。リハーサルでフェーダー操作やエフェクトの切り替えを記録すると、同じ伴奏を認識した際に再現できます。ヘッドホン用と配信用のミックスを別々に設定し、配信用の音声をOBSへ送れます。本番前に楽曲認識と音声ルーティングを確認してください。**配布ページ：日本語（一部英語）。**
- [Streamer.bot](https://streamer.bot/) — チャットや配信プラットフォームのイベントから、アバターやシーンの操作を実行するツール。[VTube Studio連携](https://docs.streamer.bot/guide/integrations/vtube-studio)でモデル、表情、ホットキーを操作し、OBSの制御とも組み合わせられます。Windows向けで、[macOS・Linuxでの導入](https://docs.streamer.bot/get-started/installation)は実験的です。**サイト・ドキュメント：英語。**

- [OBS Spout2 Plugin](https://github.com/Off-World-Live/obs-spout2-plugin) — VTube StudioやVSeeFaceの設定画面を映さず、透過したアバター映像をOBSへ取り込む64ビットWindows向けプラグイン。使用するOBSのバージョンに対応したリリースが必要です。アプリごとの設定は[VTube Studioの取り込みガイド](https://github.com/DenchiSoft/VTubeStudio/wiki/Recording-Streaming-with-OBS)または[VSeeFaceのガイド](https://www.vseeface.icu/spout)を参照してください。**リポジトリ・ガイド：英語。**

- [Inochi Session](https://github.com/Inochi2D/inochi-session) — Inochi Creatorで制作したInochi2Dモデルを動かし、配信するためのアプリ。[公式ダウンロードページ](https://inochi2d.com/download/)でWindows・macOS・Linux向けの無料版を提供していますが、リポジトリには開発途上で本番利用向けではないと明記されています。**リポジトリ・ダウンロードページ：英語。**
- [VBridger](https://store.steampowered.com/app/1898830/VBridger/?l=english) — VTube Studioや対応するVRM環境へ送るフェイストラッキング入力を調整する、Windows向け有料アプリ。高度な表情制御には対応したモデルのリギングが必要で、独自の出力の作成にはEditor DLCが必要です。VMC出力は顔のデータのみで、頭・眼球の回転や身体の動きは送れません。[公式導入ガイド](https://github.com/PiPuProductions/VBridger-Documentation/wiki/1.-Getting-Started)を参照してください。**リンク先製品ページ・ガイド：英語。**

- [SlimeVR](https://slimevr.dev/) — IMUを用いた3D VTuber向けのフルボディトラッキングシステム。サーバーソフトウェアはオープンソースで、[互換性ガイド](https://docs.slimevr.dev/misc/compatibility.html#vtubing-and-motion-capture)にVMC経由でのVNyan・Warudo対応が記載されています。完成品を購入するか自作するなどして、対応トラッカーを別途用意する必要があります。**サイト・ガイド：英語。**
- [VRM Posing Desktop](https://store.steampowered.com/app/1895630/VRM_Posing_Desktop/) — アバターのサムネイル、透過画像、短いMP4動画を制作するための、ACHIOKIによる有料ポージングツール。VRM 1.0、VRM Animation（.vrma）、FBX・GLB形式の小物に対応しています。モデルのリギング用エディターではなく、ポーズ付けとコンテンツ制作のためのツールです。**リンク先製品ページ：英語。**

- [VMagicMirror](https://malaybaku.github.io/VMagicMirror/) — 64ビットWindowsでキーボード、マウス、コントローラーの入力に合わせてVRMアバターを動かし、作業配信やゲーム実況に使えるアプリ。VR機器は不要で、マイクによるリップシンクや、任意のWebカメラによる頭部トラッキングにも対応しています。[無料のStandard Edition](https://malaybaku.github.io/VMagicMirror/download/)では一部のハンドトラッキング、VMC、Buddy機能に制限があり、有料のFull Editionも提供されています。**サイト・ドキュメント：英語・日本語。**

- [iFacialMocap](https://www.ifacialmocap.com/) — Face ID搭載のiPhoneから、対応するアバターアプリへフェイストラッキングを送るアプリ。[VSeeFaceでの設定](https://www.vseeface.icu/)にはARKitブレンドシェイプを用意したアバターと、iPhone・PCを同じネットワークに接続する環境が必要です。[iOS版](https://www.ifacialmocap.com/download/)には広告なしの有料版と広告付きの無料版があります。**サイト：英語・日本語。リンク先VSeeFaceガイド：英語。**

- [StreamElements Alerts & Overlays](https://streamelements.com/features/overlays) — Twitchのフォローやサブスク登録の通知など、配信用アラートとオーバーレイを作成・カスタマイズできます。[公式設定ガイド](https://docs.streamelements.com/selive/guides/overlays-and-alerts)に従ってOBSのブラウザソースとして追加します。オーバーレイのURLは公開しないでください。基本のアラートとオーバーレイは無料です。**サイト・ガイド：英語。**
- [OverlayCast Emoji Rain](https://overlaycast.com/ja/create/emoji-rain) — YouTube Live・Twitch・Kickのチャット絵文字に反応し、配信画面やVTube Studioのモデル上に演出を表示するOBSブラウザソース。モデル上で使うには同じPCでOBSとVTube Studioを起動し、VTube Studio側で初回認証が必要。プレビューは無料、配信でオーバーレイとして使うにはProが必要です。**サイト：英語・日本語・韓国語・タイ語。**

- [PNGTuber Plus](https://kaiakairos.itch.io/pngtuber-plus) — 個別に動くPNGスプライトを組み合わせ、親子付け、遅れて追従する動き、跳ね・揺れ、発話・まばたきによる表示切り替えを設定してOBSへ取り込めます。Windows・macOS・Linux版があり、[ソースプロジェクト](https://github.com/kaiakairos/PNGTuber-Plus)はUnlicenseで公開されています。作者は[一部環境での性能問題](https://itch.io/t/4479727/whats-with-this-cpu-usage)を認めているため、配信前に動作確認してください。**製品ページ・リポジトリ：英語。**
- [VRM Live Viewer](https://fantom1x.booth.pm/items/1783082) — FantomによるWindows 10/11（x64）向けの無料ビューアー。VMD・BVHモーションや背景のカスタマイズを使い、VRMアバターのダンス動画を演出できます。VRM 1.0には非対応です。[公式FAQ](https://note.com/fantom1x/n/nb7c0299faa74)ではアプリ自体の営利利用が認められていますが、モデル・モーション・楽曲・プリセット素材の利用許諾は別途確認が必要です。**製品ページ：日本語・一部英語。FAQ：主に日本語。**
- [SAMMI VTube Studio Extension](https://github.com/HueVirtualCreature/SAMMIVtubeStudioExtension) — SAMMIの自動処理からVTube Studioの表情、モデル・アイテムの操作、ホットキーを実行する、HueVirtualCreatureによるMITライセンスのコミュニティ製拡張。VTube Studio 1.21.5以降、起動中のSAMMI Bridge、VTube Studio内での認証が必要です。[SAMMI Core](https://sammi.solutions/docs/download)の公式対応OSはWindows 10以降です。拡張の各リリースの要件を確認し、配信前にボタンの動作をテストしてください。**リポジトリ・ドキュメント：英語。**

- [nizima ACTION!!](https://site.nizima-action.com/en/) — モデルの読み込み、字幕、音声に合わせたリップシンクで短いアバター動画を作る、Live2D公式のブラウザー動画編集ツール。PC向けの[動作環境](https://docs.nizima-action.com/en/manual/system-requirements/)を確認してください。スマートフォンは非対応です。ベータ版ソフトウェアは[規約](https://site.nizima-action.com/ja/terms-of-use/)の範囲内で商用利用も無償ですが、提供素材には[別の利用条件](https://site.nizima-action.com/ja/material-data-terms-of-use/)があり、素材を法人が商用利用する場合は問い合わせが必要です。**サイト・ドキュメント：英語・日本語。規約は日本語が正文。**

- [Webcam Motion Capture](https://webcammotioncapture.info/ja/) — Windows 10以降・macOS Catalina以降で、Webカメラによる手・指・顔・上半身のトラッキングでVRMアバターを動かすアプリ。[設定ガイド](https://webcammotioncapture.info/ja/manual.php)では、VMC経由でVSeeFaceなどへハンドトラッキングを送る方法も説明しています。トラッキングは無料で試せますが、UIの非表示、VMC送信、FBX出力には有料プラン（サブスクリプションまたは前払い）が必要です。配信前に必要な指のボーンとカメラ共有の設定を確認してください。**サイト・ドキュメント：英語・日本語。**

- [Shoost](https://muro.fanbox.cc/posts/3419623) — アバター映像にグロー、リムライト、背景に合わせた色補正を加える、MuRoによるWindows向け合成ツール。Spout入出力でVSeeFaceなどとOBSを接続でき、OBS側にはSpoutプラグインが必要です。ベータ版は有料支援者向けに配布されています。作者は収益化動画・配信での利用を認めていますが、読み込むモデル・画像・楽曲の許諾は別途確認してください。**機能紹介：日本語。[英語ガイド](https://www.patreon.com/MuRo_CG/posts/introducing-62585593)あり。**

- [Wheel of Item](https://wheelofitem.com/ja/vtube-studio-wheel.html) — OBSのブラウザソースにルーレットを表示し、VTube Studioと連携して、止まった結果ごとに表情・ポーズ・小物などのホットキーを発動できます。基本のウェブルーレットは無料で、結果別のVTube Studioホットキー連携にはProが必要です。**設定ガイド：英語・日本語。**
- [Vモーションメーカー](https://booth.pm/ja/items/9294262) — Windows の Chrome／Edge でローカル動作する有料のモーション編集ツール。プリセット調整やタイムライン編集ができ、Live2D モデルで使えるパラメータを確認して、VTube Studio のホットキー用に `.motion3.json` を書き出せます。販売元は自分のモデルでの収益化配信・動画への利用を認めていますが、書き出したモーション単体の配布は禁止しています。**商品ページ・同梱ガイド：英語・日本語。**
- [GifSizer](https://gifsizer.com/twitch-emote-resizer) — エモート・バッジ・バナーのサイズ変更や圧縮ができる無料ブラウザツール。Twitch用は112・56・28pxのGIFを書き出し、60フレームを超えると警告します。YouTubeのメンバーシップバッジは静止画PNGで書き出せます。**サイト：英語。**
- [Stream Week Atlas](https://etorchard-csv.activecherry16.chatgpt.site/stream-week/) — 視聴者の都市に合わせた現地の日付・開始時刻で週間配信予定表を作成できます。無料ブラウザ版では、週14枠までを複数ページに分け、1都市ずつ透かしなしの1080×1350縦長PNGを書き出せます。完成した予定表は収益化したチャンネルにも使用可能ですが、使用する画像・文章の権利を確認してください。配信タイトルは自動翻訳されません。**画面：英語・日本語・繁体字中国語。**

## 学習リソース

- [Live2D Cubism チュートリアル](https://docs.live2d.com/cubism-editor-tutorials/top/) — イラストの準備から表情、体の動き、アニメーションまで、モデル制作の流れを学べる公式教材。**ドキュメント：英語・日本語。**
- [VRMドキュメント](https://vrm.dev/en/) — VRM形式と関連ツール、形式のバージョンによる違い、モデルの利用許諾について学べる公式資料。**ドキュメント：英語・日本語。英語版のURL配下にも未翻訳の日本語ページがあります。**
- [OBS Studio Quick Start Guide](https://obsproject.com/kb/quick-start-guide) — 自動構成、シーンへのソース追加、音声設定、本番配信前のテスト録画まで、初回配信の準備を学べる公式ガイド。**ガイド：英語。**

- [VRoid Studio 公式チュートリアル・ヘルプ](https://vroid.pixiv.help/hc/ja/categories/900000339606) — ピクシブによるVRoid Studio正式版の入門ガイドと、キャラクター作成、髪型のカスタマイズ、衣装テクスチャの読み込み、VRM出力を解説する画像付きガイド。出力前に、利用先アプリが対応するVRMのバージョンを確認してください。**ガイド：英語・日本語。**

- [OBS コンプレッサー・ダッキングガイド](https://obsproject.com/kb/compressor-filter) — OBS内蔵コンプレッサーでマイクの大きな音を抑え、話している間はゲーム音やBGMを下げる方法を学べる公式ガイド。各設定項目とサイドチェインによるダッキングの初期設定例を解説しています。自身の音声環境に合わせて調整してください。**ガイド：英語。**

- [OBS 複数音声トラック録画ガイド](https://obsproject.com/kb/multiple-audio-track-recording-guide) — マイク、ゲーム、BGMの音声ソースを別々のトラックに記録し、配信の切り抜き編集時に音量を調整するための公式ガイド。通常の動画プレイヤーでの再生用にトラック1へ全音声をまとめ、OBSの出力設定で必要な録画トラックを有効にします。**ガイド：英語。**
- [Twitch AutoMod ガイド](https://help.twitch.tv/s/article/how-to-use-automod?language=en_US) — Twitchチャットの保留メッセージ確認と、ブロック・許可する語句の設定を学べます。非公開のブロック語句はモデレーターにも表示されず、個人情報の保護に役立ちます。AutoModはメッセージを確認待ちにする機能で、自動でタイムアウトやBANを行うものではありません。対応言語はモデレーションのカテゴリによって異なります。**リンク先ガイド：英語。**

## 制作依頼・素材・利用条件

掲載サービスは、依頼先や素材を探すための入口です。商用利用、クレジット表記、改変、独占利用、再配布の条件は、各クリエイターや権利者に確認してください。サービスの掲載は、そこに出品されているすべての作品や出品者を推奨するものではありません。

- [VGen](https://www.vgen.co/) — モデル用イラスト、Live2Dモデリング、配信用グラフィックなどの制作を依頼できるクリエイターを探せるサービス。実績、納品内容、依頼条件は個別に確認してください。**サイト：英語。**
- [nizima](https://nizima.com/) — Live2D公式のマーケットプレイスで、Live2Dモデルやイラストを探せるサービス。作品ごとの利用条件を確認してください。**サイト：日本語。**
- [VRoid Hub](https://hub.vroid.com/en) — 3Dキャラクターとその利用条件を閲覧できるサービス。モデルが公開されていても、ダウンロード、配信利用、再配布が許可されているとは限りません。**サイト：英語・日本語。**
- [Shapeweld 無料VRMモデル](https://shapeweld.com/ja/free-vrm-models) — VRM 0.xのアバター415体をダウンロードできるカタログ。Polygonal Mindの100 Avatars 300体（CC0、ローポリ）と、MicrosoftのRocketbox 115体（MIT、リアル系）を収録。ラウンド1には表情がなくリップシンクできません。ラウンド2・3とRocketboxはリップシンクに対応しています。アカウント不要。利用前に各モデルページのライセンスを確認してください。**サイト：英語・日本語ほか8言語。**
- [Broadside Free Avatar Packs](https://broadside2037.com/free-avatar-packs) — Vector Meldrewによるリグ付きアニメ調キャラクターをテーマ別に無料配布。VRM 0.x・GLB・FBX形式で各モデルに17種類の表情を収録。一部のヘルメットは表情を隠し、目のボーンがないモデルもあります。CC0 1.0と明記されており、商用利用・改変可、クレジット表記は任意です。**サイト：英語。**
- [Live2D サンプルモデル](https://www.live2d.com/learn/sample/) — 公式サンプルモデルの構造を学ぶための資料。自身の制作物に使用する前に、対象データの利用規約を確認してください。**サイト：英語・日本語。**
- [ホロライブプロダクション 二次創作ガイドライン](https://hololivepro.com/terms/) — ホロライブ関連の二次創作を行う際に確認する権利者の公式ガイドライン。他のクリエイターの作品への利用許諾を与えるものではありません。**ガイドライン：英語・日本語。**
- [BOOTH](https://booth.pm/ja) — クリエイターのショップから3Dモデル、テクスチャ、配信素材を探せるマーケット。購入・使用前に、各商品の形式、対応アプリ、制作者が定める利用条件を確認してください。**サイト：英語・日本語。商品説明の言語は出品ごとに異なります。**

- [VN3ライセンス](https://www.vn3.org/) — アバターなどの3Dモデルを配布するための、無償で条件を設定できる利用規約テンプレートと[ジェネレータ](https://www.vn3.org/generator)。日本法と日本国内の権利者を想定しており、利用許諾は各素材で選択された条件によって異なります。**サイト：日本語。生成される規約：日本語正文、英語参考訳、韓国語・中国語の簡易翻訳。**

- [OKUMONO](https://sozaino.site/) — 配信やサムネイル向けの背景、フレームなどを探せる素材サイト。[利用規約](https://sozaino.site/kiyaku)では収益化配信での無料利用や加工がクレジット表記なしで認められていますが、素材の再配布、配信画面テンプレートの販売・不特定多数への配布、素材が主となるグッズの販売、AI学習目的での利用は禁止されています。**サイト：日本語。規約は英語・中国語・韓国語でも掲載。**

- [OpenTracks（旧DOVA-SYNDROME）](https://opentracks.com/) — 雑談・ゲーム配信向けのBGMを探せます。[ライセンス](https://opentracks.com/help/articles/license/)では、制限事項と作曲・制作者の追加条件に従う限り、商用の背景音楽として無料・クレジット表記不要で利用できます。音源ファイルの再配布、音源を流して聴かせることが主目的の配信、利用者によるContent ID登録は禁止されています。**サイト・リンク先の規約：日本語。**

- [効果音ラボ](https://soundeffect-lab.info/) — 配信の演出や編集動画に使う短い効果音を探せるサイト。[利用規約](https://soundeffect-lab.info/agreement/)に従うことで、商用利用や加工を無料・クレジット表記不要で行えます。効果音集や音源を組み込んだ素材テンプレートを含む再配布、アダルト作品への利用、AI学習、これらの効果音を使用した楽曲のYouTube Content ID登録は禁止されています。**サイト・規約：日本語。**

- [DailySounds](https://dailysounds.org/?ref=vtuberres) — 配信の演出や編集動画に使える効果音や環境音（通知音、シュッという風切り音、おもしろ系・ミーム系の音、雨音など）をブラウザで試聴し、アカウント登録なしでMP3・WAV・OGG形式でダウンロードできるサイト。[ライセンス](https://dailysounds.org/license)では、収益化した配信を含む商用利用や加工を無料で行え、クレジット表記は任意です。音源ファイルそのものの再販売や効果音集・ライブラリとしての再アップロード、Content ID登録は禁止されています。映画・ゲーム・ブランド名を含むファンメイド・ミーム系の音もあるため、商用利用の前に確認してください。**サイト・ライセンス：英語。**

## VTuber検索と公開クレジット

検索サービスやデータベースで手がかりを見つけたら、元のプロフィール、告知、ポートフォリオを確認してください。キャラクターデザイン、イラスト、Live2Dモデリング、3Dモデリング、衣装ごとの制作担当は区別します。一つの担当表記から、他の工程も同じ人が担当したと推測しません。

- [Holodex](https://holodex.net/) — VTuberの配信や動画を探せるサービス。[公式フロントエンドリポジトリ](https://github.com/HolodexNet/Holodex)でプロジェクト情報とソースコードを確認できます。**リポジトリ：英語。**
- [ホロライブ公式タレントプロフィール](https://hololive.hololivepro.com/talents/) — 公式プロフィールと、掲載されているイラストレーターのクレジットを確認できるページ。たとえば[一伊那尓栖のプロフィール](https://hololive.hololivepro.com/en/talents/ninomae-inanis/)にはイラストレーターが記載されていますが、制作担当者全員を網羅した一覧ではありません。**サイト：英語・日本語。**
- [VTuber図鑑](https://vtuberzukan.com/) — VTuber、クリエイター、会社・事務所・団体の項目を備えたディレクトリ。**サイト：日本語・英語・中国語。掲載内容は言語によって異なります。関係性の開示：本リストの管理者が手がけるプロジェクトです。**

## 開発者向けリソース

- [UniVRM](https://github.com/vrm-c/UniVRM) — UnityでVRMアバターを読み込み・書き出しするための実装。VRMコンソーシアムのGitHub Organizationで管理されています。**ドキュメント：英語・日本語。**
- [three-vrm](https://github.com/pixiv/three-vrm) — Three.jsを使ったWebアプリでVRMアバターを読み込み、扱うためのライブラリ。**リポジトリ：英語。**
- [VMC Protocol](https://protocol.vmc.info/english.html) — 対応アプリ間でモーションや表情のデータをやり取りするための、OSCを利用した公開プロトコル仕様。**仕様書：英語・日本語。**

- [OpenSeeFace](https://github.com/emilianavt/OpenSeeFace) — Webカメラの顔の特徴点をUDPで送り、付属のUnity受信コンポーネントと組み合わせてアバタートラッキングを実装するためのライブラリ。単体でアバターを動かすアプリではありません。コードとモデルはBSD-2-Clauseで公開されており、バイナリ版を再配布する場合は同梱のサードパーティーライセンス表記も必要です。**リポジトリ・ドキュメント：英語。**

- [pyvts](https://github.com/Genteki/pyvts) — 独自のトラッキングパラメータなど、VTube Studio用プラグインを開発するための、GentekiによるMITライセンスのPythonライブラリ。接続とVTube Studio側での認証は[チュートリアル](https://genteki.github.io/pyvts/toctree2_tutorial.html)を参照してください。単体のトラッキングアプリではなく、開発用ライブラリです。**リポジトリ・ドキュメント：英語。**

- [godot-vrm](https://github.com/V-Sekai/godot-vrm) — VRM 0.0・1.0アバターの読み込み、VRM 1.0の書き出し、MToon描画に対応する、独自アバターアプリ開発向けのV-Sekai製Godotアドオン。[Asset Library版](https://godotengine.org/asset-library/asset/2031)はGodot 4.1以降向けです。コードはMITライセンスですが、サンプルモデルには別のライセンスが適用されます。記載された機能上の制限を確認してください。VRM Animation（.vrma）は未実装です。**リポジトリ：英語・日本語。一部未翻訳。**
- [uOSC](https://github.com/hecomi/uOSC) — hecomiによる、MITライセンスのUnity向けOSCクライアント・サーバーライブラリ。[VMC Protocol公式サンプル](https://protocol.vmc.info/Sample)では、uOSCを使ってVRMのボーンや表情データを送受信しています。単体のトラッキングアプリやVMCの完全な実装ではなく、通信ライブラリです。サンプルが指定するUnity・UniVRMの依存関係を確認してください。**リポジトリ：英語。リンク先サンプル：英語・日本語。**
- [Digital Human Live Games](https://github.com/sikongrufeng/digital-human-live-games) — JSON Lines 形式で受け取った中国語のチャットコマンドを OBS のテキストソースに表示するテキストカードに変換する Python 3.10 以上向けのツール。オフライン再生例を同梱。配信中のコメントの取得には別途アダプターが必要です。**ドキュメント：英語 / 中国語。**
- [emote-specs](https://github.com/ImageBranch/emote-specs) — エモートやバッジの寸法・容量などの入力値を確認し、アニメーションGIFを容量上限に合わせるためのMITライセンスのJavaScriptツール。仕様表では公開情報と実測値を区別しています。**リポジトリ：英語。関係の開示：無料のエモートリサイズツールを運営するImageBranchが管理しています。**

## 掲載方針と追加・修正の提案

実用的な用途があり、提供元と一次情報が確認できるリソースを優先します。汎用ツールもVTuber活動での用途が明確であれば対象です。転載サイトより、公式製品ページ、公式ドキュメント、クリエイター自身のページを優先します。

リソースを提案する際は、次の点を確認してください。

1. 正式なURLと、どのような作業に役立つかを簡潔に記載する。
2. 適切なカテゴリを選び、既存の項目と重複していないか確認する。独立した学習資料としての用途がなければ、ドキュメントは既存項目にリンクを追加する。
3. サイトやドキュメントの言語を明記する。同じカテゴリの別製品から、対応OS、料金、ライセンスを推測しない。
4. 制作クレジットには、VTuber本人、権利者、または担当クリエイターによる公開情報を示す。分かる範囲で担当工程とモデル・衣装のバージョンを明記し、不明な担当は補完しない。
5. プロジェクトとの関係を開示し、英語版と日本語版の内容を揃える。

非公開の個人情報、前世・転生・別名義についての推測、流出データや無断配布モデル、本人の許可なく作られた音声クローン素材は掲載対象外です。声、外見、交友関係から人物の同一性を推測しません。


