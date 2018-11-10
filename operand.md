# Operand

## オペランド

オペランド OP ::= { C | [M] R [C] }  

  即値 C ::= { 11_cccccc }+  
  修飾子 M ::= { 11_cccccc }+  
  レジスタ R ::= { 10_rrrrrr }+  

OPJ [分岐オペランド](operand#分岐オペランド)   
OPL 論理演算オペランド  
OPA 算術演算オペランド  
OPM アドレッシングモード  


***


### 分岐オペランド
/C/R/RC/RR/RRC/RRR/MR/MRR  

| operand | code | 意味 |
|:--|:--|:--|
| なし | なし | %Pdを判定し1命令スキップ |
| const | {11cccccc}+ | %Pdを判定し相対分岐 |
| %Ra | 10rrrrra | %Pdを判定し%Raが示す番地へ分岐 |
| %Ra,const | 10rrrrra {11cccccc}+ | %Ra-0を判定し相対分岐 |
| %Ra,%Rb | 10rrrrra 10rrrrrb | %Ra-%Rbを判定し1命令スキップ |
| %Ra,%Rb,const | 10rrrrra 10rrrrrb {11cccccc}+ | %Ra-%Rbを判定し相対分岐 |
| %Ra,%Rb,%Rc | 10rrrrra 10rrrrrb 10rrrrrc | %Ra-%Rbを判定し%Rcが示す番地へ分岐 |
| M,%Ra | {11cccccc}+ 10rrrrra | トラップ Mはトラップ番号 %Raは無視 |
| M,%Ra,%Rb | {11cccccc}+ 10rrrrra 10rrrrrb | トラップ Mはトラップ番号 %Ra-%Rbを判定し実行 |

- 修飾子  
M[4:0] トラップ番号  

### 論理演算オペランド
/C/R/RC/RR  

| operand | code | 意味 |
|:--|:--|:--|
| %Pd | なし | 単項演算 |
| %Pd,const | {11cccccc}+ | 二項演算 %Pd⊗const |
| %Pd,%Ra | 10rrrrra | 二項演算 %Pd⊗%Pa |
| %Ra,const | 10rrrrra {11cccccc}+ | 二項演算 %Pa⊗const |
| %Ra,%Rb | 10rrrrra 10rrrrrb | 二項演算 %Pa⊗%Pb |

### 算術演算オペランド
/C/R/RC/RR/RCR/RRR  

| operand | code | 意味 |
|:--|:--|:--|
| %Pd | なし | 単項演算 |
| %Pd,const | {11cccccc}+ | 二項演算 %Pd⊗const |
| %Pd,%Ra | 10rrrrra | 二項演算 %Pd⊗%Pa |
| %Ra,const | 10rrrrra {11cccccc}+ | 二項演算 %Pa⊗const |
| %Ra,%Rb | 10rrrrra 10rrrrrb | 二項演算 %Pa⊗%Pb |
| %Ra,const,%Rb | 10rrrrra {11cccccc}+ 10rrrrrb | 三項積和演算 ±%Ra×const±%Rb |
| %Ra,%Rb,%Rc | 10rrrrra 10rrrrrb 10rrrrrc | 三項積和演算  ±%Ra×%Rb±%Rc |

※%Raと%Rbの符号、乗算の符号付き/符号なしはオペコードによって変わる  

- 算術演算修飾子  
M[3:0] 浮動小数点の丸めモード  

### MIMD演算
RCR/RRR  

| operand | code | 意味 |
|:--|:--|:--|
| %Ra,const,%Rb | 10rrrrra {11cccccc}+ 10rrrrrb | %Ra⊗const,⊗=%Rb |
| %Ra,%Rb,%Rc | 10rrrrra 10rrrrrb 10rrrrrc | %Ra⊗%Rb,⊗=%Rc |

- 算術演算修飾子  
M[3:0] 浮動小数点の丸めモード  

### アドレッシングモード
/C/R/RC/RR  

| operand | code | 意味 |
|:--|:--|:--|
| なし | なし | バリア命令など |
| [const] | {11cccccc}+ | 絶対アドレス |
| [%Ra] | 10rrrrra | レジスタ指定アドレス |
| [%Ra+const] | 10rrrrra {11cccccc}+ | レジスタ＋オフセット |
| [%Ra+%Rb] | 10rrrrra 10rrrrrb | レジスタ＋レジスタ |

- 修飾子  
M=0 Effective Address下位でエンディアン指定  
M≠0 即値エンディアン指定  

