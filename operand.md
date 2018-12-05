# Operand

## オペランド

オペランド OP ::= { C | [M] R [C] }  

  即値 C ::= { 11_cccccc }+  
  修飾子 M ::= { 11_mmmmmm }+  
  レジスタ R ::= { 10_rrrrrr }+  

OPJ [分岐オペランド](operand#分岐オペランド)   
OPL [論理演算オペランド](operand#論理演算オペランド)  
OPA [算術演算オペランド](operand#算術演算オペランド)  
OPM [アドレッシングモード](operand#アドレッシングモード)  
OPD [汎用レジスタ書き込み](operand#汎用レジスタ書き込み)  
OPN [レジスタ属性](operand#レジスタ属性)  


***


### 分岐オペランド
/null/C/R/RC/MR  

| operand | code | 意味 |
|:--|:--|:--|
| なし | なし | %Pdを判定し1命令スキップ |
| const | {11cccccc}+ | %Pdを判定し相対分岐 |
| %Ra | 10aaaaaaa | %Pdを判定し%Raが示す番地へ分岐 |
| M,%Ra | 10aaaaaa {11cccccc}+ | トラップ Cはトラップ番号 %Raは無視 |

- 修飾子  
なし  

### 論理演算オペランド
/null//C/R/RC/RR  

| operand | code | 意味 |
|:--|:--|:--|
| %Pd | なし | 単項演算 |
| %Pd,const | {11cccccc}+ | 二項演算 %Pd⊗const |
| %Pd,%Ra | 10rrrrra | 二項演算 %Pd⊗%Ra |
| %Ra,const | 10rrrrra {11cccccc}+ | 二項演算 %Ra⊗const |
| %Ra,%Rb | 10rrrrra 10rrrrrb | 二項演算 %Ra⊗%Rb |

- 修飾子  
なし  


### 算術演算オペランド
/null/C/R/RC/RR  

| operand | code | 意味 |
|:--|:--|:--|
| %Pd | なし | 単項演算 |
| %Pd,const | {11cccccc}+ | 二項演算 %Pd⊗const |
| %Pd,%Ra | 10rrrrra | 二項演算 %Pd⊗%Ra |
| %Ra,const | 10rrrrra {11cccccc}+ | 二項演算 %Ra⊗const |
| %Ra,%Rb | 10rrrrra 10rrrrrb | 二項演算 %Ra⊗%Rb |

※%Raと%Rbの符号、乗算の符号付き/符号なしはオペコードによって変わる  

- 修飾子  
なし  

### MIMD演算
RCR/RRR  

| operand | code | 意味 |
|:--|:--|:--|
| %Ra,const,%Rb | 10rrrrra {11cccccc}+ 10rrrrrb | %Ra⊗const,⊗=%Rb |
| %Ra,%Rb,%Rc | 10rrrrra 10rrrrrb 10rrrrrc | %Ra⊗%Rb,⊗=%Rc |

- 修飾子  
なし  

### アドレッシングモード
/null/C/R/RC/RR/RRC/RRR  

| operand | code | 意味 |
|:--|:--|:--|
| なし | なし | バリア命令など |
| [%PC+const] | [M] {11cccccc}+ | PC相対アドレス |
| [%Ra] | [M] 10rrrrra | %Raレジスタ指定アドレス |
| [%Ra+const] | [M] 10rrrrra {11cccccc}+ | レジスタ%Ra＋オフセット |
| [%Ra+%Rb] | [M] 10rrrrra 10rrrrrb | レジスタ%Ra＋レジスタ%Rb |
| #asi,[%Ra+const] | [M] 10rrrrra 10rrrASI {11cccccc}+ | ASI空間 レジスタ%Ra＋オフセット |
| #asi,[%Ra+%Rb] | [M] 10rrrrra 10rrrrrb 10rrrASI | ASI空間 レジスタ%Ra＋レジスタ%Rb |

- 修飾子  
M=0 Effective Address下位でエンディアン指定  
M≠0 即値エンディアン指定  最下位bitから1,2,4,...バイト単位で入れ替える  
M指定なし　Effective Addressのアライメントチェックを行う

### 汎用レジスタ書き込み
/R/RR  

| operand | code | 意味 |
|:--|:--|:--|
| %Ra | [M] 10rrrrra | %Pdを%Raに書き込み |
| %Ra,%Rb | [M] 10rrrrra 10rrrrrb | %Pdを%Raに、%Peを%Rbに書き込み |

- 修飾子  
m[0] パーシャルライト %Raのサイズが%Pdよりも大きい場合、%Raの下位バイトから%Pdのサイズ分を%Pdの値で置き換える。  
m[3:1] 浮動小数点を保存するときの丸めモード    

### レジスタ属性
/null/R/RR/RRR  


| operand | code | 意味 |
|:--|:--|:--|
| なし | なし | サイズ/型/レーン　クリア |
| #Size | 10ssssss | サイズ指定 |
| #Size,#Type | 10ssssss 10tttttt | サイズ指定　型指定 |
| #Size,#Type,#Lane | 10ssssss 10tttttt 10llllll | サイズ指定　型指定 レーン指定 |

- 修飾子  
なし
