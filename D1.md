# TEE

## TEE命令  
%Pdの値を指定したレジスタに保存する。浮動小数点型の場合は丸めを指定できる。  

| assembly | code | 機能 |
|:--|:--|:--|
| tee[.M] %Rd | 00_dddddd [M] | Pdを%ddddddに保存 |  
| tee[.M] %Rd,%Re| 00_dddddd [M] 10_rrrrrr | Peを%rrrrrrに保存 |

## モディファイア[M]

備考