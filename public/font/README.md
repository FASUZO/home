## Logo 花体字（Pacifico）

`Pacifico-Regular.woff2` 为**全量** Pacifico 字体（805 个字符，含完整拉丁字母与符号），供站点 Logo 的花体字使用。

> 历史上该文件曾是仅含 31 个字符的子集（`!'.0123456789HOSWcdeilmnoprstvy`），换域名或站名后会出现 `u`、`z` 等字母回退为系统衬线体、与花体混排的问题。子集版本已废弃，请勿再使用。

## 重新生成 woff2

若需替换字体或重新压缩：

1. 安装依赖（需 brotli 以启用 woff2 编码）

```bash
pip install fonttools brotli
```

2. 转换（`compress` 为无损格式转换，不改动字形）

```bash
python -m fontTools.ttLib.woff2 compress Pacifico-Regular.ttf
```

也可直接做字符子集并一步输出 woff2（体积更小）：

```bash
pyftsubset Pacifico-Regular.ttf --unicodes=U+0020-007E --flavor=woff2 --output-file=Pacifico-Regular.woff2
```

3. 同步修改 `src/style/style.scss` 的 `@font-face` 与 `index.html` 的 preload 引用路径。

原始 TTF 已在转换后移出仓库（避免 `dist` 重复打包约 630 KB），如需取回：
`git log --oneline -- public/font/Pacifico-Regular-all.ttf` 找到对应提交后
`git show <commit>:public/font/Pacifico-Regular-all.ttf > Pacifico-Regular-all.ttf`。
