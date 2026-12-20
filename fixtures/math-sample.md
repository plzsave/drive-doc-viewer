# TeX数式表示テスト

この文書では、ObsidianのコアMathJaxと同じ `$...$` / `$$...$$` 記法を確認できます。

## インライン数式

型付け判断 $\Gamma \vdash t : T_{\textit{effect}}$ と、余モナド $D(X) = \mathbb{N} \to X$ を文中に表示します。

金額のドル記号はエスケープして `\$20` と書けば、数式にはなりません。

## 番号付きブロック数式

$$\Gamma \vdash t : T_{\textit{effect}} \tag{1}$$

## 複数行数式

$$
\begin{aligned}
\mathrm{track}_\Gamma(f, g)(\gamma, \varphi)
  &= (f(\gamma),\, \varphi \circ g) \\
\mathrm{recover}_\Gamma(\gamma, \varphi)
  &= (\varphi(\gamma),\, \mathrm{id}_\Gamma)
\end{aligned}
$$

## 場合分け

$$
\mathrm{target}_n(\gamma) \coloneqq
\begin{cases}
\bot & \text{if } d_n \nsubseteq \mathrm{dom}(\sigma_\gamma) \\
(k \in d_n) \mapsto \mathrm{provider}_k(\gamma) & \text{otherwise}
\end{cases}
$$

## 引用内の数式

> **定理。** 次の等式が成り立つ。
>
> $$
> \begin{array}{ccc}
> \Gamma & \xrightarrow{\;f\;} & \Gamma \\
> \downarrow & & \downarrow \\
> \partial\Gamma & \xrightarrow{\;\mathrm{track}\;} & \partial\Gamma
> \end{array}
> $$

## 数式として処理しない箇所

インラインコード `$not_math$` とコードブロック内はそのまま表示します。

```text
$$not_math$$
$also_not_math$
```
