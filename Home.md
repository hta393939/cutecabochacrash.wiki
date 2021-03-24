## HSP3.6β3 から HSP3.6β5 への移植

今のところ無し。Web 版が劇的に速くなった感じ。

## HSP3.5β4 から HSP3.6β3 への移植

- デフォルトだとアニメーション再生しなくなったので `gpact` を明示的に呼ぶ。
- `findobj` の当たりビット判定が正常になった。


- 多分 .gpb がデフォルト材質ではだめになった。


## その他

### ここのでは使ってない要素

#### indexedDB 使えるらしい

```javascript
ENV.HSP_SYNC_DIR = '/save';
```

HSP3dish で書き出し

```hsp3
bsave "/save/touched", buf
devcontrol "syncfs"
```

HSP3dish で読み取り

```hsp3
exist "/save/touched"
if strsize > 0 {
    buf = ""
    bload "/save/touched", buf
}
```