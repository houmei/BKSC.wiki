# Logic

## 論理演算

|code|mnemonic|flag|意味|
|:---|:---|:---:|:---|
|0000 | AND | A and B | AND |
|0001 | OR | A or B | OR | 
|0010 | XOR | A xor B | XOR |
|0011 | SELA | A | Select A |
|0100 | ANDN | !A and B | AND |
|0101 | ORN | !A or B | OR |
|0110 | ALL0 | 0 | All 0 |
|0111 | SELB | B | Select B |
|1000 | NAND | !(A and B) | NAND |
|1001 | NOR | !(A or B) | NOR |
|1010 | NXOR | !(A xor B) | NXOR |
|1011 | NSELA | !A | not A |
|1100 | NANDN | !(!A and B)  | NAND |
|1101 | NORN | !(!A or B) | NOR |
|1110 | ALL1 | 1 | All 1 |
|1111 | NSELB | !B | not B |

***

補足
- SPARCではUnorederdを含めた大小関係14パターンで条件を判断する。AlphaはUnorderedを無視する。
