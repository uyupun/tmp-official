# tmp-official

- [uyupun/official](https://github.com/uyupun/official) 開発難航に伴う一時的なオフィシャルサイト

## Setup

- [mise](https://mise.jdx.dev/) を使用して環境を構築する
  - `.node-version` ファイルはCloudflareがNode.jsのバージョンを把握するために残している

```bash
$ mise trust
$ mise install
$ npm install
$ npm run prepare  # ignore-scripts=true のため npm install では実行されない
$ npm run dev -- --host
```

## License

- ソースコード: [MIT License](./LICENSE)
- コンテンツ(テキスト、画像、その他素材): [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) © 2025 xuxyu ... PUNPOPUNPO Technologies
