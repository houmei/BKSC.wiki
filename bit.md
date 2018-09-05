# Bit

## ビット操作

### 1オペランド
ビット列より数値情報を得る  

|code|mnemonic|flag|意味|
|:---|:---|:---:|:---|
| 000 | POPC | 0 | All 0 |
| 001 | CLZ | 1 | All 1 |
| 010 | CTZ | A | Select A |
| 011 | Reserved | !A | not A |
| 100 | Reserved | B | Select B |
| 101 | Reserved | !B | not B |
| 110 | Reserved | A xor B | XOR |
| 111 | Reserved | !(A xor B) | NXOR |

***

補足

