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
| %Ra | 10_rrrrrr | %Raが示す番地へ分岐 |
| %Ra,%Rb | 10_rrrrra 10_rrrrrb | %Ra-%Rbの結果を判定し1命令スキップ |
| %Ra,%Rb,const | 10_rrrrra 10_rrrrrb { 11cccccc }+ | %Ra-%Rbの結果を判定し相対分岐 |
| %Ra,%Rb,%Rc | 10_rrrrra 10_rrrrrb 10_rrrrrc | %Ra-%Rbの結果を判定し%Rcが示す番地へ分岐 |


### 演算オペランド

### アドレッシングモード



