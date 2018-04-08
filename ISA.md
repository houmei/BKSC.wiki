# Instruction Set Architecture

## 概要

- ロードストアアーキテクチャの3オペランド命令セット
- 命令は8bit/1バイト単位の可変長命令
- 命令はMSBが0のオペコードから始まる。後ろにオペランドが続くことがある。

## 基本フォーマット

命令列 Stream := {CO|CO OP}*  
オペコード CO := {CO1|CO2|CO3}  
1バイト命令 CO1 := {J1|A1|L1|M1}  
2バイト命令 CO2 := {J2|A2|L2|M2|S2|R2}  
2バイト命令 CO3 := {L3|M3}  
オペランド OP := {C|R|RR|RC|RRC|CR|CRR|CRC|CRRC}  
即値 C := {11_cccccc}*  
レジスタ R := 10_rrrrrr




  
