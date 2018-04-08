# Instruction Set Architecture

## 概要

- ロードストアアーキテクチャの3オペランド命令セット
- 命令は8bit/1バイト単位の可変長命令
- 命令はMSBが0のオペコードから始まる。後ろにオペランドが続くことがある。

## 基本フォーマット

命令列 Stream := {CO|CO OP}*  
オペコード CO := {CO1|CO2|CO3}  
オペランド OP := {C|R|RR|RC|RRC|CR|CRR|CRC|CRRC}  
