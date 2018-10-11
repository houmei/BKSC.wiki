# Logic

## 単項論理演算
※ パターン'1xxx'は数値の結果を返す  

|code|mnemonic|機能|意味|
|:---|:---|:---:|:---|
| 0000 | ALL0 | 0 | All 0 |
| 0001 | ALL1 | 1 | All 1 |
| 0010 | NOP | A | Select A |
| 0011 | NOT | !A | not A |
| 0100 | - | - | - |
| 0101 | - | - | - |
| 0110 | - | - | - |
| 0111 | - | - | - |
| 1000 | POPC | func | ビットを数える |
| 1001 | CLZ | func | 先頭(MSB)から0が連続している数 |
| 1010 | CTZ | func | 末尾(LSB)から0が連続している数 |
| 1011 | - | -  | - |
| 1100 | - | - | - | 
| 1101 | - | - | - |
| 1110 | - | - | - |
| 1111 | - | - | - |

## 二項論理演算

|code|mnemonic|機能|意味|
|:---|:---|:---:|:---|
| 0000 | - | - | - |
| 0001 | - | - | - |
| 0010 | - | - | - |
| 0011 | - | - | - |
| 0100 | SELB | B | Select B |
| 0101 | NSELB | !B | not B |
| 0110 | XOR | A xor B | XOR |
| 0111 | NXOR | !(A xor B) | NXOR |
| 1000 | AND | A and B | AND |
| 1001 | NAND | !(A and B) | NAND |
| 1010 | ANDN | !A and B | AND |
| 1011 | NANDN | !(!A and B)  | NAND |
| 1100 | OR | A or B | OR | 
| 1101 | NOR | !(A or B) | NOR |
| 1110 | ORN | !A or B | OR |
| 1111 | NORN | !(!A or B) | NOR |

## MIMD論理演算

|code|mnemonic|機能|意味|
|:---|:---|:---:|:---|
| 0000 | ALL0 | 0 | ※オペランド無視 |
| 0001 | ALL1 | 1 | ※オペランド無視 |
| 0010 | SELA | A | ※オペランド無視 |
| 0011 | NSELA | !A | ※オペランド無視 |
| 0100 | SELB | B | Select B |
| 0101 | NSELB | !B | not B |
| 0110 | XOR | A xor B | XOR |
| 0111 | NXOR | !(A xor B) | NXOR |
| 1000 | AND | A and B | AND |
| 1001 | NAND | !(A and B) | NAND |
| 1010 | ANDN | !A and B | AND |
| 1011 | NANDN | !(!A and B)  | NAND |
| 1100 | OR | A or B | OR | 
| 1101 | NOR | !(A or B) | NOR |
| 1110 | ORN | !A or B | OR |
| 1111 | NORN | !(!A or B) | NOR |

***

補足  
単項 REV,1bit ROTATE/SHIFT ?  
二項 シフト操作 ?  

https://keisanki.at.webry.info/201701/article_1.html