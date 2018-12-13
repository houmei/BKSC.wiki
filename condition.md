# Condition

## 分岐条件

- 分岐条件のフラグは、演算結果のRfとして与えられる  
- 分岐条件は 論理演算/整数演算/浮動小数点演算/メモリ操作 に分けられる  

### 整数演算

 レジスタRaからレジスタRbを引いた結果を以下のフラグで表す。  
Z ... 演算結果がゼロ  
N ... 演算結果がマイナス (最上位ビットMSBが1)  
V ... 演算結果が2の補数の範囲外　オーバーフロー  
C ... 演算結果が符号なしの加算でキャリー発生/符号なし減算の場合はボロー発生  
　これらの状態により、RaとRbの大小比較ができる。  

- 一致/不一致(符号付き、符号なし共通)  
　**Z** Equal (Ra==Rb)  
  **!Z** Not Equal (Ra!=Rb)  
- 大小(符号付き)  
　**N xor V** Less than (Ra<Rb)  
　**!(N xor V)** Greater or Equal (Ra>=Rb)  
　**Z or (N xor V)** Less or Equal (Ra<=Rb)  
　**!(Z or (N xor V))** Greater than (Ra>Rb)  
- 大小(符号なし)  
　**C or Z** Less or Equal Unsigned  
　**!(C or Z)** Greater Unsigned  
　**C** Less than Unsigned  
　**!C** Greater or Equal Unsigned  

|code|mnemonic|flag|意味|
|:---|:---|:---:|:---|
|0000 | N | 0 | Never |
|0001 | A | 1 |Always | 
|0010 | LEU | C or Z | Less or Equal Unsigned |
|0011 | GTU | !(C or Z) | Greater Than Unsigned |
|0100 | LT | N xor V | Less Than |
|0101 | GE | !(N xor V) | Greater or Equal |
|0110 | LE | Z or (N xor V) | Less or Equal |
|0111 | GT | !(Z or (N xor V)) | Greater Than |
|1000 | CS / LTU | C | Carry Set / Less Than Unsigned |
|1001 | CC / GEU | !C | Carry Clear / Greater or Equal Unsigned |
|1010 | VS | V | Overflow Set |
|1011 | VC | !V | Overflow Clear |
|1100 | NEG | N | Negative |
|1101 | POS | !N | Positive |
|1110 | E | Z | Equal |
|1111 | NE | !Z | Not Equal |

### 論理演算

　論理演算の比較結果は整数演算に準じる。数値の大小比較は行わない。  
　数値演算条件のサブセット  

|code|mnemonic|flag|意味|
|:---|:---|:---:|:---|
|0000 | N | 0 | Never |
|0001 | A | 1 | Always | 
|0010 | - | - | Reserved |
|0011 | - | - | Reserved |
|0100 | - | - | Reserved |
|0101 | - | - | Reserved |
|0110 | - | - | Reserved |
|0111 | - | - | Reserved |
|1000 | CS | C | Carry Set |
|1001 | CC | !C | Carry Clear |
|1010 | VS | V | Overflow Set |
|1011 | VC | !V | Overflow Clear |
|1100 | NS | N | MSB=1 |
|1101 | NC | !N | MSB=0 |
|1110 | ZS | Z | All0 |
|1111 | ZC | !Z | Not All0 |

### 浮動小数点演算

　演算結果の符号ビットと残りのビットが非0かどうかで判断する。片方がNaNなど比較不能な場合はUnorederedとなる。  
内部で使うフラグは以下の通り。  

L Less  
G Greater  
E Equal  
U Unordered  

|code|mnemonic|flag|意味|
|:---|:---|:---:|:---|
|0000 | N | 0 | Never |
|0001 | A | 1 | Always | 
|0010 | FERR | | Floating Error Occured |
|0011 | FNE | L or G | Floating Not Equal |
|0100 | FGE | E or G | Floating Greater or Equal |
|0101 | FLE | E or L | Floating Less or Equal |
|0110 | FU | U | Floating Unordered |
|0111 | FO | !U | Floating Ordered |
|1000 | FGT | G | Floating Greater Than |
|1001 | -FNGT | G | Reserved |
|1010 | FLT | L | Floating Less Than |
|1011 | -FLT | L | Reserved |
|1100 | FNEG | | Floating Negative |
|1101 | FPOS | | Floating Positive |
|1110 | FEQ | E | Floating Equal |
|1111 | -FNEQ | !E | Reserved |

### メモリ操作

|code|mnemonic|flag|意味|
|:---|:---|:---:|:---|
|0000 | N | 0 | Never |
|0001 | A | 1 | Always | 
|0010 | - | - | Reserved |
|0011 | - | - | Reserved |
|0100 | - | - | Reserved |
|0101 | - | - | Reserved |
|0110 | - | - | Reserved |
|0111 | - | - | Reserved |
|1000 | M | M | On Main Storage |  
|1001 | NM | !M | On Cache |  
|1010 | U | U | On Unified Chache |  
|1011 | NU | !U | Not On Unified Chache |  
|1100 | I | I | On Internal Chache |  
|1101 | NI | !I | Not On Internal Chache |  
|1110 | C | C | Cachable Space |  
|1111 | NC | !C | NonCachable Space |  

***

補足
- SPARCではUnorederdを含めた大小関係14パターンで条件を判断する。AlphaはUnorderedを無視する。
