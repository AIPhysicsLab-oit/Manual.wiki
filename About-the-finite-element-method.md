# 有限要素法について

## 今回、参考になった文献です

[1]https://www.photon-cae.co.jp/technicalinfo-list/technicalinfo/876/  
[2] https://www.3wells-computing.com/index.php/ja/lnews/16-tech-note/onelab-gmsh-getdp/electrostatic-problems  
[3] https://qiita.com/atily17/items/fa8abcc4d778c16fa11a  
[4] https://www.3wells-computing.com/index.php/ja/lnews/15-tech-note/onelab-gmsh-getdp


## はじめに
### 電磁界の有限要素法を学ぶに当たって必要となる前提知識

* 電磁気学や簡単なベクトル解析　→[0.1へ](#電磁気学の基本)

* 簡単な偏微分方程式や微分方程式の知識　→[0.2へ]()
* わかってる人は　→[１から]()

## 復習
## 電磁気学の基本
### 内積
内積の性質  
1　交換法則 a𝒂∙𝒃=𝒃∙𝒂  
2　分配法則 𝒂∙(𝒃+𝒄)=𝒂∙𝒃+𝒂∙𝒄  
3　定数倍(線形性) (𝑘𝒂)∙𝒃=𝑘(𝒂∙𝒃)

### 外積

### ベクトル解析

### マクスウェル方程式

| 法則                         | 積分形                                     | 微分形                   |
| :--------------------------- | :----------------------------------------- | :----------------------- |
| ガウスの法則(電界)           | ∮16_S▒〖E∙ds=Q/ε_0 〗                      | ∇∙E=ρ/ε_0                |
| ガウスの法則(磁界)           | ∮16_S▒〖B∙ds=0〗                           | ∇∙B=0                    |
| ファラデーの法則             | ∮16_C▒〖E∙dr=∫16_S▒〖-∂B/∂t∙dS〗〗         | ∇×E=-∂B/∂t               |
| アンペア・マクスウェルの法則 | ∮16_C▒〖B∙dr=∫16_S▒〖(ε_0  ∂D/∂t+J)∙dS〗〗 | ∇×B=ε_0 μ_0  ∂E/∂t+μ_0 J |
|                              |                                            |                          |


