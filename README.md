# canvas-tutorial

## Path

描画オブジェクトを指す。

```ts
/* キャンバスコンテキストの取得 */
const ctx : CanvasRenderingContext2D = canvas.getContext("2d");
/* パスオブジェクトの新規作成 */
const path : Path2D = new Path2D();
/* サブパスの新規作成 */
path.moveTo(x, y);
/* オブジェクトをキャンバスに追加 */
ctx.addPath(path);

```

<dl>
<dt><code>ctx</code> CanvasRenderingContext2D</dt><dd>
<code>HTMLCanvasElement.prototype.getContext("2D")</code> で得られるキャンバス全体
</dd>
<dt>path</dt><dd>オブジェクト</dd>
<dt> </dt><dd> </dd>
</dl>



## アフィン変換行列

<details><summary>詳細な説明</summary>

xy座標平面における回転 $ R_\theta $ は指数表記 $ e^{i\theta}$ 、複素数表記 $ \cos\theta + i\sin\theta$ のほかに、
行列表記 $\begin{pmatrix*} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix*}$ 
でも表すことができる（体に関する同型写像である）。\
言い換えると、虚数単位 $i$ は、二次元行列
  $\begin{pmatrix*} 0 & -1 \\ 1 & 0 \end{pmatrix*}$ 
で表すことができる。

座標 $P = \begin{pmatrix*} x \\ y \end{pmatrix*}$ を、$x$ 方向に $ a $ 倍、$y$ 方向に $b$ 倍に拡大し、角 $\theta$ だけ回転し、変位 $ \mathbf v = \begin{pmatrix*} \Delta x \\ \Delta y \end{pmatrix*} $ だけ平行に移動するような変換 $ T: \begin{pmatrix*} x \\ y \end{pmatrix*} \mapsto \begin{pmatrix*} x' \\ y' \end{pmatrix*} $
は、以下のように表示できる。

$$
\begin{pmatrix*} x' \\ y' \end{pmatrix*} = 
\begin{pmatrix*} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix*}
\begin{pmatrix*} a & 0 \\ 0 & b \end{pmatrix*}
\begin{pmatrix*} x \\ y \end{pmatrix*} + 
\begin{pmatrix*} \Delta x \\ \Delta y \end{pmatrix*} 
$$

この変換 $ T $ は線形変換では無い為、扱いづらい。
ここで、拡大係数行列を用いることで、統一的な表現を目指す。

すなわち、
$
\begin{pmatrix*} x' \\ y' \\ 1 \end{pmatrix*} = A \begin{pmatrix*} x \\ y \\ 1 \end{pmatrix*}
$
を満たすような行列 $ A = 
\begin{pmatrix*}
  a & b & c \\
  d & e & f \\
  0 & 0 & 1
\end{pmatrix*} $
を考える。
$$
\begin{align*}
\begin{pmatrix*} x' \\ y' \\ 1 \end{pmatrix*} 
& = 
& \begin{pmatrix*} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix*}
\begin{pmatrix*} a & 0 & 0 \\ 0 & b & 0 \\ 0 & 0 & 1 \end{pmatrix*}
& \begin{pmatrix*} x \\ y \\ 1 \end{pmatrix*}
& \!\!\!\!\! + \begin{pmatrix*} \Delta x \\ \Delta y \\ 1 \end{pmatrix*} 
\\ 
& =\begin{pmatrix*} 1 & 0 & \Delta x \\ 0 & 1 & \Delta y \\ 0 & 0 & 1 \end{pmatrix*} 
\!\!\!\!\! & \begin{pmatrix*} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix*}
\begin{pmatrix*} a & 0 & 0 \\ 0 & b & 0 \\ 0 & 0 & 1 \end{pmatrix*}
& \begin{pmatrix*} x \\ y \\ 1 \end{pmatrix*}
&\end{align*}
$$
このようにして、平行移動を行列の積によって表すことができた。

なお、せん断（画像を立体的に回転させる変形）も以下のように表現できる。
$$
\begin{pmatrix*} x' \\ y' \\ 1 \end{pmatrix*} 
= 
\begin{pmatrix*} 1 & 0 & 0 \\ \tan\phi & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix*}
\begin{pmatrix*} 1 & \tan\psi & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix*}
\begin{pmatrix*} x \\ y \\ 1 \end{pmatrix*}
$$
ただし、 $\phi$ は $x$ 軸からの角度、 $\psi$ は $y$ 軸からの角度である。

### 参考

[回転行列とは～定義・求め方・性質～](https://mathlandscape.com/rotation-matrix/)\
[アフィン変換（平行移動、拡大縮小、回転、スキュー行列）](https://imagingsolution.net/imaging/affine-transformation/)\
[アフィン変換/平行移動だって変換行列で](https://qiita.com/yuba/items/7fb6a49adfda8fa466d8)

</details>
