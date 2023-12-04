# Pix2Tex
## Pix2Texについて
論文の数式の画像をlatexの書式に変換したいことはかなり頻繁にあると思います。 
Mathpixというツールもありますが，まあまあお高い...。

そんな悩みは　Pythonのライブラリ pix2tex で実現できます。  
以下のページに詳細がありますので気になる人はどうぞ  
[https://github.com/lukas-blecher/LaTeX-OCR]

### 導入方法
Pix2TexではPythonとPytorchを最初に導入しないといけません  


#### Pythonのインストール
まずはpythonがインストールされているかどうかを確認してください。  
コマンドプロンプトで  
```command
py -V
```
を実行して、`Python 3.xx.xx`が表示されていれば成功  
私はPython 3.12.00でPix2Texが対応していませんでした。  
Python 3.11.6ではPytorchが対応していません([2023/12/01現在](https://pypi.org/project/torch/))。[参照](https://self-development.info/pytorch%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%AB%E5%A4%B1%E6%95%97%E3%81%97%E3%81%9F%E5%A0%B4%E5%90%88%E3%81%AB%E3%83%81%E3%82%A7%E3%83%83%E3%82%AF%E3%81%99%E3%81%B9/#google_vignette)  
もちろん、古すぎてもはじかれる恐れがあるかもしれないので、Python3.9.xx-Python3.10.xxくらいをインストールするようにしましょう。  
以下のページから`Download Windows installer (64-bit)`　をダウンロードしてインストールしてください
https://www.python.org/downloads/windows/ 

↓Pythonをインストールする際必ず`add python.exe to PATH`にチェックを入れてください  
![スクリーンショット_2023-12-01_144809](uploads/b00c5472c7bfa18c24eb2847e458d6de/スクリーンショット_2023-12-01_144809.png)  
こだわりがなければ`Install Now`  

コマンドプロンプトで`py -V`を実行して、`Python 3.xx.xx`が表示されていれば成功  
同様に`pip -V`もチェック  
適宜、pipは必要ならばupgradeしてください。  

#### Pytorchのインストール
Pythonが正しいバージョンでインストールされていれば問題なくインストールできるはずです。
下記のサイトにて
https://pytorch.org/get-started/locally/  
↓適切なものを選択(選択したものはオレンジ色になっている。)  
![スクリーンショット_2023-12-01_145840](uploads/3c81c9a5cef5de1f8d164f05b97a53a5/スクリーンショット_2023-12-01_145840.png)  
`Run this Command:`をコピー(画像においては`pip3 install torch torchvision torchaudio`)  
コマンドプロンプトで先ほどコピーした、コマンドを実行  
```
例）pip3 install torch torchvision torchaudio
```

#### pix2tex[gui]のインストール
コマンドプロンプトで  
```
pip install "pix2tex[gui]"
```

>**NOTE**
> 2023/12/01現在,`pip install "pix2tex[gui]`で自動的にインストールされるライブラリが新しすぎるためpix2texが対応していませんので下記の操作を行い対象のソフトをダウングレードしてください。[参照](https://github.com/lukas-blecher/LaTeX-OCR/issues/330)
>```
>pip uninstall -y PyQt6 PyQt6-Qt6 PyQt6-sip PyQt6-WebEngine PyQt6-WebEngine-Qt6
>```
>```
>pip uninstall -y PySide6 PySide6-Addons PySide6-Essential shiboken6
>```
>```
>pip install PyQt6==6.5.1 PyQt6-Qt6==6.5.1 PyQt6-WebEngine-Qt6==6.5.1 PyQt6-WebEngine==6.5.0
>```
>```
>pip install PySide6-Essentials==6.5.1 PySide6==6.5.1 PySide6-Addons==6.5.1 shiboken6==6.5.1
>```

#### latexocrの実行
コマンドプロンプトで  
```
latexocr
```
![スクリーンショット__197_](uploads/d30c26212c18071b06e211ac657bc7ea/スクリーンショット__197_.png)  
この画面が出たら成功です。


### Pathの通し方
もし、コマンドラインで`py`や、`pip`が通らない場合
システム環境変数を設定する必要があります。  
設定から`env`で検索して**システム環境変数**の設定を開きます。  
![スクリーンショット_2023-12-01_152555](uploads/196aed8639b52b005b1d153a1d430cbe/スクリーンショット_2023-12-01_152555.png)  

**環境変数**を選択  
![スクリーンショット_2023-12-01_152947](uploads/cb791f2f48404eca91c050ba3d2fec1e/スクリーンショット_2023-12-01_152947.png)  

システム環境変数から**Path**を選択>編集  
![スクリーンショット_2023-12-01_153025](uploads/5b6de4aeb6534f873d54561be482e63e/スクリーンショット_2023-12-01_153025.png)  

環境変数名の編集で、空欄を選択し、PythonのPathとScriptフォルダのPathを記入  
![スクリーンショット_2023-12-01_153121](uploads/031e8e700449c670b481932e3db0b43a/スクリーンショット_2023-12-01_153121.png)  

'OK'を3回押して3ウィンドウを閉じる。(この時、`OK`を押さない場合、正しく環境変数が設定できません。)

```
pip install PyQt6-Qt6==6.5.1
pip install PyQt6==6.5.1
pip install PyQt6-WebEngine==6.5.0
pip install PyQt6-WebEngine-Qt6==6.5.1
https://github.com/lukas-blecher/LaTeX-OCR/issues/257



```