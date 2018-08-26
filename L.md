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
- データのサイズは第一引数に合わせて補正される。
- 論理演算を行うときのデータの型は無視する。結果の型は第一引数に合わせる。
- オペランドの定数constは最上位ビットが符号拡張される。
- フラグFの変化はZ(All0)とN(MSB=1)。

## 例外
- Illigal Opecode(Logical operation) 不正命令(論理演算)
- Reserved Opecode(Logical operation)　命令エミュレーショントラップ(論理演算)
- Illigal Opeland(Logical operation) 不正オペランド(論理演算)
- Reserved Opeland(Logical operation) 未サポートオペランド(論理演算)

## 二項論理演算命令

### AND

第一引数と第二引数の論理積  
%Rd = %r1 and %r2  

| assembly | code |
|:---|:---|
| AND %temp,const | 00100000 {11cccccc}+ |
| AND %temp,%Ra | 00100000 10aaaaaa |
| AND %Ra,const | 00100000 10aaaaaa {11cccccc}+ |
| AND %Ra,%Rb | 00100000 10aaaaaa 10bbbbbb |
| AND %temp,const,%Rd | 01010000 10dddddd {11cccccc}+ |
| AND %temp,%Ra,%Rd | 01010000 10dddddd 10aaaaaa |
| AND %Ra,const,%Rd | 01010000 10dddddd 10aaaaaa {11cccccc}+ |
| AND %Ra,%Rb,%Rd | 01010000 10dddddd 10aaaaaa 10bbbbbb |

### OR

### XOR

### SELA

### ANDN

### ORN

### ALL0

### SELB

### NAND

### NOR

### NXOR

### NSELA

### NANDN

### NORN

### ALL1

### NSELB

## 単項論理演算命令

### NOT

### POPC

### CLZ

### CTZ