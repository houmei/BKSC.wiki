# Bit

## ビット操作

### 0オペランド
ビット列より数値情報を得る  

|code|mnemonic|意味|
|:---|:---|:---|
| 000 | POPC | Population Count |
| 001 | CLZ | Count Leading 0 |
| 010 | CTZ | Count Trailing 0 |
| 011 | Reserved | - |
| 100 | Reserved | - |
| 101 | Reserved | - |
| 110 | Reserved | - |
| 111 | Reserved | - |

### 1オペランド

|code|mnemonic|意味|
|:---|:---|:---|
| 000 | ZEXT pos | ゼロ拡張 |
| 001 | SEXT pos | 符号拡張 |
| 010 | SHUF pattern | ビットシャッフル |
| 011 | SHUFB pattern | バイトシャッフル |
| 100 | Reserved | - |
| 101 | Reserved | - |
| 110 | Reserved | - |
| 111 | Reserved | - |

### 2オペランド

|code|mnemonic|意味|
|:---|:---|:---|
| 000 | REPLACE pos,size | ビット置き換え |
| 001 | REPLACEB pos,size | バイト置き換え |
| 010 | Reserved | - |
| 011 | Reserved | - |
| 100 | Reserved | - |
| 101 | Reserved | - |
| 110 | Reserved | - |
| 111 | Reserved | - |


***

補足

