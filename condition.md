# Condition

## 分岐条件

### 整数演算
|code|nemonic|
|:---|:---|
| 0000 | BN / Branch Never |
| 0001 | BA / Branch Always | 

0010 BE / Branch Equal 

0011 BNE / Branch Not Equal 

0100 BNEG / Branch Negative 

0101 BPOS / Branch Positive 

0110 BVS / Branch if Overflow Set 

0111 BVC / Branch if Overflow Clear 

1000 BCS / Branch if Carry Set / BLU Less than Unsigned 

1001 BCC / Branch if Carry Clear / BGEU Greater or Equal Unsigned 

1010 BLEU Branch Less or Equal Unsigned 

1011 BGU Branch Greater than Unsigned 

1100 BL Branch Less than 

1101 BGE Branch Greater or Equal 

1110 BLE Branch Less or Equal 

1111 BG Branch Greater than 







- 汎用レジスタ R 4本〜64本(〜512本)

　汎用レジスタのサイズ 2ⁿバイト単位(n≧0)

- プログラムカウンタ PC

　汎用レジスタと同一サイズ。アドレス空間は2ⁿバイト単位となる。
