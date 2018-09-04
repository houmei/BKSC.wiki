# Operand

## オペランド

オペランド OP ::= { C | [M] R [C] }  

  即値 C ::= { 11_cccccc }+  
  修飾子 M ::= { 11_cccccc }+  
  レジスタ R ::= { 10_rrrrrr }+  

### 分岐オペランド

| operand | code | 意味 |
|:--|:--|:--|
| なし | なし | 1命令スキップ |
| const | { 11cccccc }+ | 相対分岐 |
| %Ra | 10rrrrra | %Raが示す番地へ分岐 |
| %Ra,%Rb | 10rrrrra 10rrrrrb | %Ra-%Rbを判定し1命令スキップ |
| %Ra,%Rb,const | 10rrrrra 10rrrrrb { 11cccccc }+ | %Ra-%Rbを判定し相対分岐 |
| %Ra,%Rb,%Rc | 10rrrrra 10rrrrrb 10rrrrrc | %Ra-%Rbを判定し%Rcが示す番地へ分岐 |
| M,%Ra | { 11cccccc }+ 10rrrrra | トラップ Mはトラップ番号 %Raは無視 |
| M,%Ra,%Rb | { 11cccccc }+ 10rrrrra 10rrrrrb | トラップ Mはトラップ番号 %Ra-%Rbを判定し実行 |


### 演算オペランド

### アドレッシングモード



