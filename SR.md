# Special Registers

## 特殊レジスタ
　特殊レジスタは各種設定を参照する。
_Uで名前が終わる特殊レジスタはユーザモードで参照される。上位のスーパバイザモードでより小さい値に書き換えてユーザモードを呼び出すことができる。  


## レジスタのサイズ
- MAX_REGISTER_WIDTH_S  
- MAX_REGISTER_WIDTH_U  

## 汎用レジスタの本数
- MAX_GENERAL_REGISTERS_S  
- MAX_GENERAL_REGISTERS_U  

## 汎用レジスタのレーン数
- MAX_LANE_S  
- MAX_LANE_U  

## アトミック操作のメモリアクセス保証幅
- MAX_ATOMIC_LOADSTORE_WIDTH

## 整数乗算命令が扱えるレジスタサイズ
- MAX_MULTIPLY_WIDTH_S  
- MAX_MULTIPLY_WIDTH_U  

## サポートする浮動小数点の精度
- MAX_FLOATING_PRECISION_S  
- MAX_FLOATING_PRECISION_U  

## サポートする十進浮動小数点の精度
- MAX_DECIMAL_FLOATING_PRECISION_S  
- MAX_DECIMAL_FLOATING_PRECISION_U  

## トラップベクタ
- TRAP_VECTOR_ADDRESS

## 外部割り込み
- NUMBER_OF_INTERRUPTS_S  
- INTERRUPT_MASK_S  

## メモリオーダリング
- MEMORY_ORDERING

## コード領域の指定
- CODE_BEGIN_U
- CODE_END_U

