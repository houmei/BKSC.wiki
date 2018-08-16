# Condition

## 分岐条件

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
|0010 | E | Z | Equal |
|0011 | NE | !Z | Not Equal |
|0100 | NEG | N | Negative |
|0101 | POS | !N | Positive |
|0110 | VS | V | Overflow Set |
|0111 | VC | !V | Overflow Clear |
|1000 | CS / LTU | C | Carry Set / Less Than Unsigned |
|1001 | CC / GEU | !C | Carry Clear / Greater or Equal Unsigned |
|1010 | LEU | C or Z | Less or Equal Unsigned |
|1011 | GTU | !(C or Z) | Greater Than Unsigned |
|1100 | LT | N xor V | Less Than |
|1101 | GE | !(N xor V) | Greater or Equal |
|1110 | LE | Z or (N xor V) | Less or Equal |
|1111 | GT | !(Z or (N xor V)) | Greater Than |

### 論理演算

　論理演算の比較結果は整数演算に準じる。数値の大小比較は行わない。  


|code|mnemonic|flag|意味|
|:---|:---|:---:|:---|
|0000 | N | 0 | Never |
|0001 | A | 1 | Always | 
|0010 | ZS | Z | All0 |
|0011 | ZC | !Z | Not All0 |
|0100 | NS | N | MSB=1 |
|0101 | NC | !N | MSB=0 |
|0110 | VS | V | Overflow Set |
|0111 | VC | !V | Overflow Clear |
|1000 | CS | C | Carry Set |
|1001 | CC | !C | Carry Clear |
|1010 | - | - | Reserved |
|1011 | - | - | Reserved |
|1100 | - | - | Reserved |
|1101 | - | - | Reserved |
|1110 | - | - | Reserved |
|1111 | - | - | Reserved |

### 浮動小数点演算

　演算結果の符号ビットと残りのビットが非0かどうかで判断する。片方がNaNなど比較不能な場合はUnorederedとなる。  
内部で使うフラグは以下の通り。  

L Less  
G Greater  
E Equal  
U Unordered  

E Floating Equal  
L|G Floating Not Equal  
E|G Floating Greater or Equal  
G Floating Greater than  
E|L Floating Less or Equal  
L Floating Less than  
U Floating Unordered


|code|mnemonic|flag|意味|
|:---|:---|:---:|:---|
|0000 | N | 0 | Never |
|0001 | A | 1 | Always | 
|0010 | FEQ | E | Floating Equal |
|0011 | FNE | L or G | Floating Not Equal |
|0100 | FNEG | | Floating Negative |
|0101 | FPOS | | Floating Positive |
|0110 | FU | U | Floating Unordered |
|0111 | FO | !U | Floating Ordered |
|1000 | FERR | | Floating Error Occured |
|1001 | - | | Reserved |
|1010 | - | | Reserved |
|1011 | - | | Reserved |
|1100 | FLT | L | Floating Less Than |
|1101 | FGE | E or G | Floating Greater or Equal |
|1110 | FLE | E or L | Floating Less or Equal |
|1111 | FGT | G | Floating Greater Than |



***

補足
- SPARCではUnorederdを含めた大小関係14パターンで条件を判断する。AlphaはUnorderedを無視する。
