# Condition

## 分岐条件

### 整数演算
|code|mnemonic|意味|
|:---|:---|:---|
|0000 | N | Never |
|0001 | A | Always | 
|0010 | E | Equal |
|0011 | NE | Not Equal |
|0100 | NEG | Negative |
|0101 | POS | Positive |
|0110 | VS | Overflow Set |
|0111 | VC | Overflow Clear |
|1000 | CS/LTU | Carry Set / Less than Unsigned |
|1001 | CC/GEU | Carry Clear / Greater or Equal Unsigned |
|1010 | LEU | Less or Equal Unsigned |
|1011 | GTU | Greater than Unsigned |
|1100 | LT | Less than |
|1101 | GE | Greater or Equal |
|1110 | LE | Less or Equal |
|1111 | GT | Greater than |



- 汎用レジスタ R 4本〜64本(〜512本)

　汎用レジスタのサイズ 2ⁿバイト単位(n≧0)

- プログラムカウンタ PC

　汎用レジスタと同一サイズ。アドレス空間は2ⁿバイト単位となる。
