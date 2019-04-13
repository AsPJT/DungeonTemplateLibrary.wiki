# [VS2019のダウンロード](https://visualstudio.microsoft.com/ja/downloads/)

[>> ダウンロードリンク](https://visualstudio.microsoft.com/ja/downloads/)

[![1_2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/ca1e353b-34da-f013-a4b1-234efae01ed4.png)](https://visualstudio.microsoft.com/ja/downloads/)

---

[**VS2019のダウンロードリンク**](https://visualstudio.microsoft.com/ja/downloads/)の **"コミュニティ"** の **"無料ダウンロードボタン"** を押します。

---

![2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/603960a2-31f5-c816-0aed-1779df255e2f.png)

![2_2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/67f8a739-b31e-d376-1f23-9f88ba617e13.png)

---

ダウンロードされた **"exeファイル"** を押して実行します。

---

![3.PNG](https://qiita-image-store.s3.amazonaws.com/0/213065/be514b0a-b8d3-3aa2-f5c2-de4768499a38.png)

---

**"続行"** を押します。

---

![4.PNG](https://qiita-image-store.s3.amazonaws.com/0/213065/93aea39d-1690-a4f4-6b5a-a5e80fe7ba46.png)

---

インストール画面が出ます。

---

![5_2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/ff3444c6-1a7f-adbd-db45-d0cf67bcbe9e.png)

---

今回の解説ではC++をインストールします。
**"C++によるデスクトップ開発"**にチェックを入れて、右下の**"インストール"** を押します。

---

![6.PNG](https://qiita-image-store.s3.amazonaws.com/0/213065/2fd6de7a-cac5-3730-cb7d-58e4b3ae1d5a.png)

---

インストールが開始されました。

---

![8.png](https://qiita-image-store.s3.amazonaws.com/0/213065/db0133fd-0866-b9d1-ddc1-aedbb42c77f7.png)

---

インストールが終わりました。

---

![9.png](https://qiita-image-store.s3.amazonaws.com/0/213065/b7f2a1b8-7904-1182-cfd3-6badd8b0c3cd.png)

---

ログインページが出るので、アカウント情報を記入してログインします。
既にログインしている方は自動的に飛びます。

---

![10_2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/281aa85e-0775-ac01-27ab-5d686c66f185.png)

---

ホームが表示されました。
**"新しいプロジェクトの作成"** を押します。

---

![11_2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/4fb55466-2726-6dc9-8cd7-bfc5fe34e3f5.png)

---

**"空のプロジェクト"** を選択し、右下の **"次へ"** を押します。

---

![12_2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/e758b4af-2e2d-aca5-ebe5-b1f699a99f3d.png)

---

右下の **"作成"** を押します。

---

![13.png](https://qiita-image-store.s3.amazonaws.com/0/213065/efa2fa95-cf4a-b313-6269-b96fad988fc8.png)

---

**"プロジェクト"** が作成されました。
ソースファイルが無いのでソースファイルを追加しましょう。

---

![14_2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/3814917e-998c-abe6-1600-d0cee87f6887.png)

---

右にある **"ソリューションエクスプローラー"** の欄にある
**"ソースファイル"** を右クリックして、 **"追加"** にマウスカーソルを合わせ、
**"新しい項目"** を押します。

---

![15_2.png](https://qiita-image-store.s3.amazonaws.com/0/213065/40913616-fa27-857d-b38f-2e075a2db6f6.png)

---

**"追加"** を押します。

---

![16.png](https://qiita-image-store.s3.amazonaws.com/0/213065/148ec47a-deb4-c102-21fd-2f72310b79f4.png)

---

**"ソースファイル"** が追加されました。

---

![17.png](https://qiita-image-store.s3.amazonaws.com/0/213065/cf1914eb-545a-0351-9684-1089400ecbbc.png)

```cpp
#include <iostream>

int main() {
	std::cout << "Hello, Visual Studio 2019!";
}
```

---

早速、上記のコードを実行してみましょう。
**"[Ctrl + F5]"** を押して **"ビルド・実行"** します。

---

![18.png](https://qiita-image-store.s3.amazonaws.com/0/213065/3dbb0abb-98b1-0550-2f52-86170727e5a6.png)

実行できました！
