# 論理演算命令

## 命令フォーマット

オペコード  
1バイト命令 0010_lgic  
2バイト命令 0101_lgic 10_dddddd  


論理演算フォーマット [lgic](logic)

## 動作

- レジスタまたはバイパス値を引数として論理演算を行う。
- 演算結果DとフラグFが次命令にバイパスされる。補助結果Eは無効となる。
- %Rdの指定がない場合は演算結果Dが保存されない。
- データのサイズは第１引数に合わせて補正される。
- 論理演算を行うときのデータの型は無視する。結果の型は第１引数に合わせる。
- オペランドの定数constは最上位ビットが符号拡張される。
- フラグFの変化はZ(All0)とN(MSB=1)。

## 例外
- Illigal Opecode(Logical operation) 不正命令(論理演算)
- Reserved Opecode(Logical operation)　命令エミュレーショントラップ(論理演算)
- Illigal Opeland(Logical operation) 不正オペランド(論理演算)
- Reserved Opeland(Logical operation) 未サポートオペランド(論理演算)

## 二項論理演算命令

### AND

第１引数と第２引数の論理積  
%Rd = %r1 and %r2  

| assembly | code | operation |
|:---|:---|:--|
| AND %temp,const | 00101000 {11cccccc}+ | %Rd = %temp and const |
| AND %temp,%Ra | 00101000 10aaaaaa | %Rd = %temp and %Ra |
| AND %Ra,const | 00101000 10aaaaaa {11cccccc}+ | %Rd = %Ra and const |
| AND %Ra,%Rb | 00101000 10aaaaaa 10bbbbbb | %Rd = %Ra and %Rb |
| AND %temp,const,%Rd | 01011000 10dddddd {11cccccc}+ | %Rd = %temp and const |
| AND %temp,%Ra,%Rd | 01011000 10dddddd 10aaaaaa | %Rd = %temp and %Ra |
| AND %Ra,const,%Rd | 01011000 10dddddd 10aaaaaa {11cccccc}+ | %Rd = %Ra and const |
| AND %Ra,%Rb,%Rd | 01011000 10dddddd 10aaaaaa 10bbbbbb | %Rd = %Ra and %Rb |

### NAND

第１引数と第２引数の論理積の否定  
%Rd = !(%r1 and %r2)  

| assembly | code |
|:---|:---|
| NAND %temp,const | 00101001 {11cccccc}+ |
| NAND %temp,%Ra | 00101001 10aaaaaa |
| NAND %Ra,const | 00101001 10aaaaaa {11cccccc}+ |
| NAND %Ra,%Rb | 00101001 10aaaaaa 10bbbbbb |
| NAND %temp,const,%Rd | 01011001 10dddddd {11cccccc}+ |
| NAND %temp,%Ra,%Rd | 01011001 10dddddd 10aaaaaa |
| NAND %Ra,const,%Rd | 01011001 10dddddd 10aaaaaa {11cccccc}+ |
| NAND %Ra,%Rb,%Rd | 01011001 10dddddd 10aaaaaa 10bbbbbb |

### ANDN

第１引数の否定と第２引数の論理積  
%Rd = !%r1 and %r2  

| assembly | code |
|:---|:---|
| ANDN %temp,const | 00101010 {11cccccc}+ |
| ANDN %temp,%Ra | 00101010 10aaaaaa |
| ANDN %Ra,const | 00101010 10aaaaaa {11cccccc}+ |
| ANDN %Ra,%Rb | 00101010 10aaaaaa 10bbbbbb |
| ANDN %temp,const,%Rd | 01011010 10dddddd {11cccccc}+ |
| ANDN %temp,%Ra,%Rd | 01011010 10dddddd 10aaaaaa |
| ANDN %Ra,const,%Rd | 01011010 10dddddd 10aaaaaa {11cccccc}+ |
| ANDN %Ra,%Rb,%Rd | 01011010 10dddddd 10aaaaaa 10bbbbbb |

### NANDN

第１引数の否定と第２引数の論理積の否定  
%Rd = !(!%r1 and %r2)  


| assembly | code |
|:---|:---|
| NANDN %temp,const | 00101011 {11cccccc}+ |
| NANDN %temp,%Ra | 00101011 10aaaaaa |
| NANDN %Ra,const | 00101011 10aaaaaa {11cccccc}+ |
| NANDN %Ra,%Rb | 00101011 10aaaaaa 10bbbbbb |
| NANDN %temp,const,%Rd | 01011011 10dddddd {11cccccc}+ |
| NANDN %temp,%Ra,%Rd | 01011011 10dddddd 10aaaaaa |
| NANDN %Ra,const,%Rd | 01011011 10dddddd 10aaaaaa {11cccccc}+ |
| NANDN %Ra,%Rb,%Rd | 01011011 10dddddd 10aaaaaa 10bbbbbb |


### OR

### XOR

### SELA THRU NOP


### ORN

### ALL0

第１引数の型とサイズに合わせ、全ビットを1にする。第２引数は無視する。  

### SELB

第１引数の型とサイズに合わせた第２引数の値  

### NOR

### NXOR

### NSELA NOT

第１引数の否定　第２引数は無視する  
%Rd = !%r1  

| assembly | code |
|:---|:---|
| NOT %temp | 00101011 |
| NSELA %temp,const | 00101011 {11cccccc}+ |
| NSELA %temp,%Ra | 00101011 10aaaaaa |
| NSELA %Ra,const | 00101011 10aaaaaa {11cccccc}+ |
| NSELA %Ra,%Rb | 00101011 10aaaaaa 10bbbbbb |
| NOT %temp,%Rd | 010101011 10dddddd |
| NSELA %temp,const,%Rd | 010101011 10dddddd {11cccccc}+ |
| NSELA %temp,%Ra,%Rd | 01011011 10dddddd 10aaaaaa |
| NSELA %Ra,const,%Rd | 01011011 10dddddd 10aaaaaa {11cccccc}+ |
| NSELA %Ra,%Rb,%Rd | 01011011 10dddddd 10aaaaaa 10bbbbbb |


### NORN

### ALL1

第１引数の型とサイズに合わせ、全ビットを1にする。第２引数は無視する。  

### NSELB

第１引数の型とサイズに合わせた第２引数の値の否定  

## 単項論理演算命令
※単項演算命令、このままでは引数が取れない

### POPC

| assembly | code |
|:---|:---|
| POPC %temp | 00101000 |
| POPC %temp,%Rd | 010101000 10dddddd |

### CLZ

| assembly | code |
|:---|:---|
| CLZ %temp | 00101001 |
| CLZ %temp,%Rd | 010101001 10dddddd |

### CTZ

| assembly | code |
|:---|:---|
| CTZ %temp | 00101010 |
| CTZ %temp,%Rd | 010101010 10dddddd |
