# 연운 추출 도구 GUI (wwm-tools-gui)

연운(Where Winds Meet) 게임 파일에서 메시·텍스처·오디오·영상 등을 찾아보고 꺼낼 수 있는 윈도우용 GUI 도구입니다.
[wwm-messiah-tools](https://github.com/Zhincore/wwm-messiah-tools)를 기반으로 한국어 UI를 얹었습니다 (한국어/English/日本語/简体中文 4개 언어 지원).

## 주요 기능

- 패키지 안 파일 목록을 이름·종류·id로 검색
- 메시 카테고리 빠른 필터: 캐릭터 / 무기 / 가구·건축 / 탈것 / 오디오
- 내용으로 종류 찾기: 이름 없는 파일도 내용을 보고 확장자를 붙여 .wem/.bnk 등으로 필터 가능
- 클릭 미리보기
  - 메시: 3D 미리보기 (드래그 회전, 휠 확대, 와이어프레임)
  - mp4: 영상 재생
  - jpg/png/.tex: 이미지 보기
  - .ttf: 폰트 미리보기
  - .json/.xml/.lua/.shader: 텍스트 보기
  - 오디오: .wem 미리듣기, .bnk는 내장 소리 목록 안내
- 내보내기: OBJ, WAV, 원본 파일

## 사용 방법

1. 릴리스에서 zip을 받아 압축을 풉니다.
2. `wwm-tools-gui.exe`를 실행합니다. (WebView2 런타임 필요, Windows 11은 기본 포함)
3. 게임 폴더를 지정하고 [목록 불러오기]를 누릅니다.
4. 오디오 등을 찾으려면 [내용으로 종류 찾기]를 한 번 실행하세요. 처음에는 몇 분 걸릴 수 있고, 이후에는 캐시로 빨라집니다.

BGM을 찾을 때는 .wem으로 거르고 크기 큰 순으로 정렬한 뒤 큰 파일부터 미리듣기 해보세요.

## 주의

- SmartScreen 경고가 뜰 수 있습니다. "추가 정보 → 실행"을 누르세요.
- 게임 파일은 동봉되어 있지 않습니다. 각자 PC에 설치된 게임에서 읽어옵니다.
- 오디오 파일은 이름이 해시 id로만 표시됩니다. 곡 제목은 알 수 없습니다.

## 라이선스

원본 도구 라이선스는 패키지 안 LICENSE 파일을 확인하세요.

## 사용한 도구

- [wwm-messiah-tools](https://github.com/Zhincore/wwm-messiah-tools) — 게임 파일 추출 코어
- [vgmstream](https://github.com/vgmstream/vgmstream) — 오디오 디코드

<details>
<summary>English</summary>

# Yeonun Extraction Tool GUI (wwm-tools-gui)

A Windows GUI tool to browse and extract meshes, textures, audio, and videos from Where Winds Meet game files.
Built on [wwm-messiah-tools](https://github.com/Zhincore/wwm-messiah-tools) with a Korean UI (4 languages supported).

## Features

- Search package files by name, type, or id
- Mesh category quick filters: Character / Weapon / Furniture·Building / Mounts / Audio
- Detect types by content: unnamed files get extensions so you can filter by .wem/.bnk etc.
- Click previews: mesh 3D (drag to rotate, wheel to zoom, wireframe), mp4 video, jpg/png/.tex images, .ttf fonts, text files, .wem audio playback, .bnk soundbank info
- Export: OBJ, WAV, original files

## Usage

1. Download the zip from Releases and extract it.
2. Run `wwm-tools-gui.exe` (WebView2 runtime required; included in Windows 11).
3. Select the game folder and click [Load list].
4. To find audio, run [Identify by content] once. It may take a few minutes the first time; afterwards it is cached.

To find BGM, filter by .wem, sort by size descending, and preview the largest files first.

## Credits

- [wwm-messiah-tools](https://github.com/Zhincore/wwm-messiah-tools) — extraction core
- [vgmstream](https://github.com/vgmstream/vgmstream) — audio decoding

## Notes

- SmartScreen may warn. Click "More info → Run anyway".
- No game files are included. The tool reads from your own installation.
- Audio files show hash ids only; track titles are not available.

</details>

<details>
<summary>日本語</summary>

# 燕雲抽出ツール GUI (wwm-tools-gui)

Where Winds Meet（燕雲）のゲームファイルからメッシュ・テクスチャ・音声・動画を探して取り出せる Windows 用 GUI ツールです。
[wwm-messiah-tools](https://github.com/Zhincore/wwm-messiah-tools) を基に韓国語 UI を載せました（4言語対応）。

## 主な機能

- パッケージ内ファイルを名前・種類・id で検索
- メッシュカテゴリのクイックフィルター：キャラクター / 武器 / 家具・建築 / 乗り物 / オーディオ
- 内容で種類を判定：名前のないファイルにも拡張子を付けて .wem/.bnk などで絞り込み可能
- クリックプレビュー：メッシュ3D（ドラッグ回転、ホイール拡大、ワイヤーフレーム）、mp4動画、jpg/png/.tex画像、.ttfフォント、テキスト、.wem再生、.bnkサウンドバンク案内
- 書き出し：OBJ、WAV、元ファイル

## 使い方

1. Releases から zip をダウンロードして展開します。
2. `wwm-tools-gui.exe` を実行します（WebView2 ランタイムが必要。Windows 11 は標準搭載）。
3. ゲームフォルダを指定して［一覧を読み込む］を押します。
4. 音声を探す場合は［内容で種類を判定］を一度実行してください。初回は数分かかることがありますが、以降はキャッシュで速くなります。

BGM を探すときは .wem で絞り、サイズの大きい順に並べて大きいファイルから試聴してください。

## 注意

- SmartScreen の警告が出る場合があります。「詳細情報 → 実行」を押してください。
- ゲームファイルは同梱されていません。各自のインストールから読み取ります。
- 音声ファイルはハッシュ id のみ表示されます。曲名は分かりません。

</details>

<details>
<summary>简体中文</summary>

# 燕云提取工具 GUI (wwm-tools-gui)

一款 Windows GUI 工具，可从《燕云十六声》(Where Winds Meet) 游戏文件中查找并提取模型、贴图、音频和视频。
基于 [wwm-messiah-tools](https://github.com/Zhincore/wwm-messiah-tools)，带韩语界面（支持4种语言）。

## 主要功能

- 按名称、类型、id 搜索包内文件
- 模型分类快速筛选：角色 / 武器 / 家具·建筑 / 载具 / 音频
- 按内容识别类型：无名文件也会标上扩展名，可按 .wem/.bnk 等筛选
- 点击预览：模型3D（拖动旋转、滚轮缩放、线框）、mp4视频、jpg/png/.tex图片、.ttf字体、文本、.wem试听、.bnk音效包说明
- 导出：OBJ、WAV、原始文件

## 使用方法

1. 从 Releases 下载 zip 并解压。
2. 运行 `wwm-tools-gui.exe`（需要 WebView2 运行时，Windows 11 自带）。
3. 指定游戏文件夹，点击［加载列表］。
4. 查找音频时请先运行一次［按内容识别类型］。首次可能需要几分钟，之后有缓存会很快。

找 BGM 时，按 .wem 筛选并按大小降序排列，从最大的文件开始试听。

## 注意

- 可能出现 SmartScreen 警告，点击“更多信息 → 仍要运行”。
- 不包含游戏文件，工具从你自己的安装中读取。
- 音频文件只显示哈希 id，无法得知曲名。

</details>

## 설명서 이미지

<details>
<summary>한국어 설명서</summary>

![한국어 설명서](wwm-tools-gui-manual.png)

</details>

<details>
<summary>English manual</summary>

![English manual](wwm-tools-gui-manual-en.png)

</details>

<details>
<summary>日本語マニュアル</summary>

![日本語マニュアル](wwm-tools-gui-manual-ja.png)

</details>

<details>
<summary>中文说明书</summary>

![中文说明书](wwm-tools-gui-manual-zh.png)

</details>
