# アーキテクチャ

## アプリケーション

- アプリ本体: `inujanken/`
- エントリポイント: `inujanken/src/main/java/inuzuki/is/inujanken/InujankenApplication.java`
- 認証設定: `inujanken/src/main/java/inuzuki/is/inujanken/SecurityConfig.java`
- 静的トップ画面: `inujanken/src/main/resources/static/index.html`

## 層の責務

- Controller: URL、HTTP要求、画面またはHTTP応答を扱う。
- Service: 利用者の操作に対応する処理を扱う。
- Mapper/Repository: データベースアクセスを扱う。
- Template: Thymeleafによる画面表示を扱う。
- Test: IssueのDoDを自動確認する。

## 変更時の約束

機能の詳細はこの文書に列挙しない。変更前にIssueへDoDと変更境界を記載し、変更後にテストとPRで確認する。設計判断が将来のIssueにも影響するときだけADRを追加する。

