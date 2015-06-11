## モジュール宣言

```verilog
module 回路名(ポート宣言);
// 回路記述
endmodule
```

例

```verilog
// モジュール宣言
module hoge(
  // ポート宣言
  input SW0, 
  output LD0
)

// 回路記述
  assign LD0 = SW0 & SW1;

endmodule // hogeモジュールここまで
```
## ポート宣言

```
input 入力信号名;
output 出力信号名; 
```

## ネット宣言

モジュール内で使用する信号線・配線の定義

ポート宣言の変数はネット宣言されたものになる．

aggin文により変数代入

```verilog
wire 信号名;
```

## バス宣言

2ビット以上の情報を格納する変数（バス）．

```verilog
input  [MSB : LSB] バス名;
output [MSB : LSB] バス名;
wire   [MSB : LSB]　バス名;
```

* aaa
* bbb
* ccc

1. aaa
1. aaa
1. aaa

例

```verilog
// 8ビットのバス宣言
input [7 : 0] hoge;
```

## レジスタ宣言

値を保持する変数の定義．フリップフロップには必要．

always文で代入可

```verilog
reg 信号名;
```

## VerilogHDLの数値表現

[ビット幅]'[基数][数値]

基数 : b, o, d, h(デフォルトd)

|数値例|ビット幅|基数|2進数表現|
|:-:|:-:|:-:|:-:|
|1|32|10|000...000|
|1'b1|1|2|1|
|2'b01|1|2|01|
|4'b1010|4|2|1010|
|8'hff|8|16|11111111|

## assign文

組み合わせ回路に使用．ネット変数に代入する．

```verilog
assign ネット型変数 = 論理式;
```

## always文

順序回路に使用．レジスタ変数に代入する．

イベント式の内容が発生したときに，always以降の命令を実行する．

```verilog
always @(イベント式1 or イベント式2 or ...)
// イベントが発生したら，以下の処理を実行する
  proc1
// 複数文を記述するには，begin - endブロックを使用する
always @(イベント式1 or イベント式2 or ...)
begin
  proc1
  proc2
end
```

```verilog
/* イベント式の記述 */
always @(信号名)
// 信号の変化が発生したら，処理を実行する
always @(信号名)
// 信号が立ち上がったら，処理を実行する
always @(posedge 信号名)
// 信号が立ち下がったら，処理を実行する
always @(negedge 信号名)
```

## ノンブロッキング代入文

同時に処理される．順序回路には，ノンブロッキング代入文を用いる．

```verilog
信号名1 <= 信号名2;
```

## 条件分岐

### if文

```verilog
if (条件式1) 
  proc1;
else if (条件式2)
  proc2;
else 
  proc3;
```

複数の文を記述する場合，begin-endブロックを使用する．

```verilog
if (条件式1)
begin
  proc11;
  proc12
end
else if (条件式2)
begin
  proc21;
  proc22;
  proc23;
else 
begin
  proc31;
  proc32;
end
```

## case文

```verilog
case (信号名)
  信号名の値1 : proc1;
  信号名の値2 : proc2;
  ...
  default    : procEX;
endcase
```

# 演算子

### 算術演算子

```+, -, *, /, %```

### 論理演算子

```!, &&, ||```

### シフト演算子

```>>, <<```

### ビット演算子

```~, &, |, ^, ~^, ~&, ~|```

### 関係演算子

```==, !=, ===, !==, <, <=, >, >=```

### その他

```?:, {}```

### 論理値

|論理値|意味|
|:-:|:-:|
|0|false|
|1|true|
|x|unknown|
|Z|high-impedance|

## インスタンス構文

モジュールをインスタンス化する．

```verilog
モジュール名 インスタンス名(ポート接続名);
```

例

```verilog
Decoder decoder1(.Q(Q), .SEG(SEG));
```

## コンポーネント宣言

モジュールをインスタンス化する．

```verilog
componet コンポーネント名
  port(ポート宣言)
end component;
```

## initial文

```verilog
/* テストの記述 */
initial 
begin
  // 各信号の初期値設定
  CLK = 0;
  SW = 0;
  LD = 0;
  
  // 自動設定された値
  // 0ns ~ 100nsまで初期値のまま
  #100;// 100ns秒後
  // #時間 処理;
  #5  SW = 1'b1;
  #10 SW = 1'b0;
  #20 SW = 1'b1;
  #30 SW = 1'b0;
  #40 $stop;// シミュレーションの停止
end
```

# 参考文献

キットで学ぶ教材研究委員会，"FPGAチャレンジャー入門編", 2013.