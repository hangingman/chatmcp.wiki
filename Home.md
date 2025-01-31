# chatmcp wiki

## 開発メモ

### Linuxでのビルドや起動


普通のビルド
```shell
$ flutter run -d linux
```

成果物を作るビルド

```shell
$ flutter build linux --release

Building Linux application...                                           
✓ Built build/linux/x64/release/bundle/chatmcp
```


### ディレクトリ構成

flutterあまり見たことがないのでメモ

- 見るべきファイル
    - ビルド環境系
        - ビルド設定: `linux/`, `.github/workflows/`, `pubspec.yaml`
        - 依存関係: `pubspec.lock`, `linux/flutter/`
        - ビルドスクリプト: `linux/main.cc`, `linux/my_application.*`

    - MCP サーバー設定: `assets/mcp_server.json`, `lib/mcp/`, `lib/provider/mcp_server_provider.dart`
    
    - API キー管理: `lib/provider/settings_provider.dart`, `lib/page/setting/`, `lib/llm/`
    
    - データベース（SQLite）: `lib/dao/`, `assets/test.db`
    
    - ロギングとエラーハンドリング: `lib/logger.dart`, `lib/utils/process.dart`
    
    - UI・設定: `lib/main.dart`, `lib/page/layout/`, `lib/page/setting/`

- 無視していいファイル
    - OS・IDE・ビルドツールのキャッシュ: `.gitignore`, `.metadata`, `android/`, `ios/`, `macos/`, `windows/`, `build/`, `.dart_tool/`, `.pub/`
    
    - 静的アセット（変更不要）: `assets/chatgpt.svg`, `assets/preview/`, `web/`
    
    - CI/CD・リリース管理: `docs/releasing.md`, `.github/workflows/build.yml`（Linux ビルド修正時のみ確認）
    
    - 自動生成ファイル: `linux/flutter/generated_*/`, `linux/flutter/ephemeral/`


