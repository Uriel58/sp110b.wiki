# 寫C語言注意事項   
* 容易寫出不是自己要的，但沒出錯  
* 寫程式要仔細  
* 語法要注意  
* 有時不能用malloc、realloc、calloc    
## 寫法  
* 淨式  
# 二CPU0  
### CPU0 = ALU + 暫存器 + 控制單元  
1. ALU  
* 加減乘除  
* 二進位整數計算  
* 小型處理器  
2. 控制單元  
* 決定ALU運算類型  
* 控制資料傳遞方向  
* 根據暫存器狀態，決定是否跳躍  
3. 暫存器  
* R0:唯讀暫存器(永遠=0)    
* R12:狀態暫存器  
* R13:堆疊暫存器  
* R14:連結暫存器  
* R15:程式計數器  
## 運作原理  

## 包含四大類的指令
* 載入儲存:LD,ST,...  
* 運算指冷:ADD,SUB,XOR,SH,ROL...  
* 跳躍指令:JMP,JGT,JGE,...  
* 堆疊指令:PUSH,POP...  
--------------------------    
* 移動指令:MOV R1,R2  
* 加法指令:ADD R1,R2,R3  
* 減法指令:SUB R1,R2,R3  
* 邏輯運算:XOR R1,R2,R3  
* 移位指令:SHL R1,R2,4  
* 比較指令:CMP R1,R2  
* 跳躍指令:JMP[0*30]  
* 條件跳躍:JLE[0*30]  
* 載入指令:LD R1,[0*28]  
* 儲存指令:ST R1,[0*32]  

<html>
<body>
<!--StartFragment--><!DOCTYPE html><ol class="ol-list" cid="n748" mdtype="list" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item md-focus-container" cid="n1457" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n1458" mdtype="paragraph" class="md-end-block md-p md-focus" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">類型:運算指令</span></p></li></ol><figure class="md-table-fig" cid="n487" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

類型 | 指令 | OP | 說明 | 語法 | 語義
-- | -- | -- | -- | -- | --
A | CMP | 10 | 比較 | CMP Ra, Rb | SW ← Ra >=< Rb
A | MOV | 12 | 移動 | MOV Ra, Rb | Ra ← Rb
A | ADD | 13 | 加法 | ADD Ra, Rb, Rc | Ra ← Rb+Rc
A | SUB | 14 | 減法 | SUB Ra, Rb, Rc | Ra ← Rb←Rc
A | MUL | 15 | 乘法 | MUL Ra, Rb, Rc | Ra ←Rb*Rc
A | DIV | 16 | 除法 | DIV Ra, Rb, Rc | Ra ← Rb/Rc
A | AND | 18 | 活首 AND | AND Ra, Rb, Rc | Ra ← Rb and Rc
A | OR | 19 | 邏輯OR | OR Ra, Rb, Rc | Ra ← Rb or Rc
A | XOR | 1A | 活首 XOR | XOR Ra, Rb, Rc | Ra ← Rb xor Rc
A | ROL+ | 1C | 向左旋轉 | ROL Ra, Rb, Cx | Ra ← Rb rol Cx
A | ROR | 1D | 向右旋轉 | ROR Ra, Rb, Cx | Ra ← Rb ror Cx
A | SHL | 1E | 向左移位 | SHL Ra, Rb, Cx | Ra ←Rb << Cx
A | SHR | 1F | 向右移位 | SHR Ra, Rb, Cx | Ra ← Rb >> Cx

</figure><!--EndFragment-->
</body>
</html>
------------------------------------------------------------------------------------------------  
<html>
<body>
<!--StartFragment--><!DOCTYPE html><ol class="ol-list" start="2" cid="n1452" mdtype="list" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item" cid="n1455" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n1456" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain md-expand" style="box-sizing: border-box;">類型:跳躍指令</span></p></li></ol><figure class="md-table-fig" cid="n1370" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

格式 | 指令 | OP | 說明 | 语法 | 語義
-- | -- | -- | -- | -- | --
J | JEQ^5 | 20 | 跳躍(相等) | JEQ Cx | if SW(=) PC ←PC+Cx
J | JNE | 21 | 跳躍(不相等) | JNE Cx | if SW(!=) PC ← PC+Cx
J | JLT | 22 | 跳躍(<) | JLT Cx | if SW(<) PC ←PC+Cx
J | JGT | 23 | 跳躍(>) | JGT Cx | If SW(>) PC ← PC+Cx
J | JLE | 24 | 跳躍(<=) | JLE Cx | if SW(<=) PC ← PC+Cx
J | JGE | 25 | 跳躍( >=) | JGE Cx | f SW(>=) PC ←PC+Cx
J | JMP | 26 | 跳躍(無條件) | JMP Cx | PC ← PC+Cx
J | SWI^5 | 2A | 軟體中斷 | SWI Cx | LR ← PC; PC ←Cx
J | CALL | 2B | 跳到副程式 | CALL Cx | LR← PC; PC ←PC+Cx
J | RET | 2C | 返回 | RET | PC ←LR

</figure><!--EndFragment-->
</body>
</html>
---------------------------------------------------------------------------------------------------------------  
<html>
<body>
<!--StartFragment--><!DOCTYPE html><ol class="ol-list" start="3" cid="n1448" mdtype="list" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item md-focus-container" cid="n2289" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n2290" mdtype="paragraph" class="md-end-block md-p md-focus" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain md-expand" style="box-sizing: border-box;">類型:堆疊指令</span></p></li></ol><figure class="md-table-fig" cid="n2296" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

格式 | 指令 | OP | 說明 | 語法 | 語義
-- | -- | -- | -- | -- | --
A | PUSH | 30 | 推入word | PUSH Ra | SP・=4;[SP] = Ra;
A | POP | 31 | 彈出word | POP Ra | Ra = [SP]; SP+=4;
A | PUSHB | 32 | 彈出byte | PUSHB Ra | SP--; [SP] = Ra; (byte)
A | POPB | 33 | 推入byte | POPB Ra | Ra = (SP]; SP++; (byte)

</figure><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><!DOCTYPE html><ul class="ul-list" cid="n2332" mdtype="list" data-mark="*" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item md-focus-container" cid="n2423" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n2424" mdtype="paragraph" class="md-end-block md-p md-focus" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">A型</span></p></li></ul><figure class="md-table-fig" cid="n2403" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

OP   31-24 | Ra 23-20 | Rb 19-16 | Rc 15-12 | Cx (12 bits) 11-0
-- | -- | -- | -- | --


</figure><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><!DOCTYPE html><ul class="ul-list" cid="n2410" mdtype="list" data-mark="*" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item md-focus-container" cid="n2421" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n2422" mdtype="paragraph" class="md-end-block md-p md-focus" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">L型</span></p></li></ul><figure class="md-table-fig" cid="n2436" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

OP   31-24 | Ra 23-20 | Rb 19-16 | Cx (16 bits) 15-0
-- | -- | -- | --


</figure><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><!DOCTYPE html><ul class="ul-list" cid="n2429" mdtype="list" data-mark="*" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item md-focus-container" cid="n2433" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative;"><p cid="n2434" mdtype="paragraph" class="md-end-block md-p md-focus" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain" style="box-sizing: border-box;">J型</span></p></li></ul><figure class="md-table-fig" cid="n2446" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

OP   31-24 | Cx (24 bits) 23-0
-- | --


</figure><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><!DOCTYPE html><ul class="ul-list" cid="n2578" mdtype="list" data-mark="*" style="box-sizing: border-box; margin: 0.8em 0px; padding-left: 30px; position: relative; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li class="md-list-item" cid="n2581" mdtype="list_item" style="box-sizing: border-box; margin: 0px; position: relative; display: list-item;"><p cid="n2582" mdtype="paragraph" class="md-end-block md-p" style="box-sizing: border-box; line-height: inherit; orphans: 4; margin: 0px 0px 0.5rem; white-space: pre-wrap; position: relative;"><span md-inline="plain" class="md-plain md-expand" style="box-sizing: border-box;">狀態暫存器Status Word (SW)</span></p></li></ul><figure class="md-table-fig" cid="n2539" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

條 | 件 | 旗 | 標 | 保留 | 中 | 斷 | 保留 | 模式
-- | -- | -- | -- | -- | -- | -- | -- | --
N | Z | C | V |   | I | T |   | M
31 | 30 | 29 | 28 | 27-8 | 7 | 6 | 5-1 | 0

</figure><!--EndFragment-->
</body>
</html>

N:負旗標(Negative)

Z:零旗標(Zero)

* 條件旗標的N、Z旗值,可以用表比較結果,當行CMP Ra,Rb動作後,可能有下列情形  
   ​		1. ​若Ra>Rb,則N=0,Z=0。  
  ​		2. 若Ra<Rb,則N=1,Z=0。  
  ​		3. 若Ra=Rb,則N=0,Z=1。  
* 如此,用來進行條件跳躍的 JGT、JGE、JLT、JLE、JEQ、JNE 等指令,就可以根據N、Z標決定是否進行跳躍  

C:進位旗標(Carry)  

V:溢位旗標(Overflow)  

1:中斷位元(Interrupt)  

T:軟體中斷位元(Trap)  

M:處理器模式(Mode)  

- M-0:使用者模式

- M=1:特權模式
### 一.定址模式

* CPUO的定址模式可分為三種

  - ​		立即定址:LDI

  - ​		相對定址:LD、ST、LDB、STB

  - ​        索引定址:LDR、STR、LBR、SBR

    

### 二.立即定址

* 格式:LDI Ra,Rb+CX
  * 範例1:
    -  LDI R1, R2+100
    - 說明:將R2+100放入R1.相當於R1=R2+100
  * 範例2:
    * LDI R1, R0+100
    * 說明:R1=R0+100-100,可以簡寫為LDI R1,100

### 三.相對定址

* 指令:LD,ST, LDB, STB
  * 範例1:
    -  LD R1, [R2+100]
    - R1=【R2+100,取出記憶體位址R2+100的内容·放入R1當中
  * 範例2:
    * ST R1, [R2+100]
    * 將R1的內容存入R2+100的記憶體中

### 四.索引定址

* 指令:LDR,STR,LBR,SBR
  * 範例:
    -  LDR R1, [R2+R3]

### 五.絕對定址

* 說明:
  * 直接存取記憶體絕對位址內容的方法
  * 範例:
    - LD R1,[100] 
  * 說明:CPU0中欲使用絕對定法,用RO作為基底
  * 範例:
    * ST R1, [R0+100]
    * 說明:因為R0暫存器永遠為0因此上述指令相於 LD R1,[100]  
## CPU0的程式執行

·在整個程式的執行過程中,指令會一個接著一個被

取出後執行,直到出現跳躍指令為止。

* 一個指令的執行可分為三個階段
  * 1.提取
  * 2.解碼
  * 3.執行
<html>
<body>
<!--StartFragment--><!DOCTYPE html>

提取 | 動作1 | 提取指令 : IR = [PC]
-- | -- | --
提取 | 動作2 | 更新計數器 : PC = PC + 4
解碼 | 動作3 | 控制單元對IR行碼後,設定資料流向開關與ALU的運算模式
執行 | 動作4 | 資料流入 ALU,經過算後,流回指定的暂存器

<!--EndFragment-->
</body>
</html>

![image](MM2.jpg)

<html>
<body>
<!--StartFragment--><!DOCTYPE html><h3 class="md-end-block md-heading" mdtype="heading" cid="n3211" style="box-sizing: border-box; break-after: avoid-page; break-inside: avoid; orphans: 4; font-size: 1.5em; margin-top: 1rem; margin-bottom: 1rem; position: relative; font-weight: bold; line-height: 1.43; cursor: text; white-space: pre-wrap; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="md-plain" md-inline="plain" style="box-sizing: border-box;">IA32的常用暫存器</span></h3><figure class="md-table-fig" cid="n3243" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

通用暫存器 | EAX,EBX,ECX,EDX
-- | --
狀態暫存器 | EFLAGS
程式計數器 | EIP
基底暫存器 | EBP
堆疊暫存器 | ESP
來源指標 | ESI
目的指標 | EDI
程式段 | CS
堆疊段 | SS
資料段 | DS
延伸段 | ES,FS,GS

</figure><!--EndFragment-->
</body>
</html>
* AH AL(8+8 bits)

* AX(16 bits)

* EAX(32 bits)

#### ADD指令的六種參數組合形式

1. ADD reg, reg 

2. ADD reg, mem

3. ADD mem, reg

4.  ADD reg, imm

5. ADD mem, imm

6. ADD accum, imm

   

#### MOV指令的九種數組合形式

1. MOV reg, reg  

2. MOV mem, reg  

3. MOV reg16, segreg  

4.  MOV segreg, reg16  

5. MOV mem, imm  

6. MOV mem16, segreg  

7. MOV reg, mem

8. MOV segreg, mem16

9. MOV reg, imm

<html>
<body>
<!--StartFragment--><!DOCTYPE html><figure class="md-table-fig" cid="n3615" mdtype="table" style="box-sizing: border-box; margin: 1.2em 0px; overflow-x: auto; max-width: calc(100% + 16px); padding: 0px; cursor: default; color: rgb(51, 51, 51); font-family: &quot;Open Sans&quot;, &quot;Clear Sans&quot;, &quot;Helvetica Neue&quot;, Helvetica, Arial, &quot;Segoe UI Emoji&quot;, sans-serif; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

類型 | 代表指令 | 屬於本類型的指令
-- | -- | --
運算 | ADD | ADD, SUB, ADC, MUL, DIV, IDIV. IMUL, SBB
運輯 | AND | AND, OR, NOT, XOR, NEG
位元 | BT | 清除:CLC,CLD,CLI,CMC
位元 | BT | 設定: SET, STC,STD,STI
位元 | BT | 測 :BT, BTC, BTR, BTS, TEST
副程式 | CALL | CALL, RET, RETN, RETF
轉換 | CBW | CBW, CDQ, CWD
比較 | CMP | CMP, CMPS, CMPSB, CMPSW, CMPSD, CMPXCHG
字元調整 | AAA | AAA, AAD, AAM, AAS. DAA, DAS
交換 | SWAP | BSWAP, XCHG, XADD, XLAT, XLATB
增減 | INC | INC,DEC
框架 | ENTER | ENTER, LEAVE
暫停 | HLT | HLT, NOP
輸入 | IN | IN, INS, INSB. INSW, INSD
輸出 | OUT | OUT, OUTS, OUTSB, OUTSW, OUTSD
中斷 | INT | INTO, IRET
跳躍 | JMP | JA, JNA, JAE, JNAE, JB, JNB, JBE, JNBE, JG, JNG, JGE, JNGE, JL, JNL,JLE, JCXZ, JECXZ
載入儲存 | LEA | LEA, LDS,LES, LFS, LGS, LSS, LAHR, LAHF, SAHF
週圈 | LOOP | LOOP, LOOPW, LOOPD, LOOPE, LOOPZ, LOOPNE, LOOPNZ
重複 | REP | REP, REPZ, REPE, REPNE, PEPNZ
移動 | MOV | MOV, MOVSX, MOVZX

</figure><br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>   

# 三  

### 前置表示法

* CPU0的組合語言一律採用目標在前的撰寫方式。

* ADD R1, R2, R3 相當於 R1=R2+R3

#### 副程式呼叫

* 單層次:參數的傳遞方法--使用暫存器

* 多層次:參數的傳遞方法--使用堆疊法

  - 避免上下層函數用到同一個存器,所產生的覆蓋現象。

  - 將LR儲存到堆疊中,以免在下一層CALL返回位址被覆蓋。

    

### 進階語法

* 定址範圍的問題
  - 避免將巨大陣列放在中間,應該放在最後面,或者用指標的方式解決巨大陣列的問題。
* 初始值
* Literal:值接將常數嵌入到指令中
  - 錢字號($)
    - 在組合語言中通常代表目前位址
    - 有些組譯器用星號*
* 假指令
  - LTORG:LTORG 提早開L
  - EQU:符號定義
  - ORG:設位址
    - ORG 的能是用重新設定組譯器的目前位址

* 運算式
* 分段
  - 假指令
  - 一個組合語言程式通常可分為
    - 程式段(.text)
    - 資料段(.data)
  - 有時會將未設初值的資料放入BSS段(.bss)中。

1. A32是目前IBMPC 上最常用的處理器

2. IBMPC的組合語言相當複雜,尤其是輸出入部分

   - 使用BIS中斷進行輸出入
   - 使用 DS中斷呼叫進行輸出入

   - 使用windows進行輸出入

3. 為了避開輸出入的問題,採用C與組合語言連結的方式

### IA32的組譯器

* 在IA32處理器上,目前常見的組譯器有
   * 微軟的MASM(採用Intel語法)
   * GNU的as或gcc(採用AT&T語法)
   * 開放原始碼的NASM(採用Intel語法)
* 使用GNU的gcc為開發工具可選
  * DevC++中的gcc
  * Cygwin中的 gcc
  * Linux平台中的gcc

# 四  

![image](MM3.png)  
![image](MM4.png)  

## 二階段的組譯方式

1. 運算元轉換: 將指令名稱轉換為機器語言 

   * 例如LD轉為00,ST轉為01等

2. 參數轉換:將暫存器轉為代號,符號轉換成機器位址

   * 例如R1轉為1,A轉為000C,B轉為0010等

3. 資料轉換:將原始程式當中的資料常數轉換為內部的機器碼

   * 例如29轉為001D

4. 目的碼產生:根據指令格式,轉換成目的碼,輸出到目的檔中。

#### 映像檔

* 映像檔:最簡單的目的碼

* 組合語言→(組譯器)→映像

### 第一階段(計算符位址)

* 1. 決定每一個指令所佔記憶空間的大小

  * 例如
    * 決定WORD、RESW 等指令所定 義的資料長度
    * 決定LD、ST等指令所佔空的大小

* 2. 計算出程式當中每一行的位址

* 3. 儲存每一個標與變數的位址

  * 例如
    * 變數A為0x000C
    * 變數B為0x0010

### 第二階段(組譯指令與資料)

* 1. 轉換指令OP欄位為機器碼

  * 例如
    * LD轉換為00
    * ST轉換為01

* 2. 轉換指令參數為機器碼

  * 例如
    * R1轉換為1
    * B轉換為000C

* 3. 轉換資料定義指令為位元值

  * 例如
    * WORD B 29 轉為 0000001D

* 4. 產生目的碼並輸出到目的檔當中

* 5. 根據指令類型

  * L型
  * A型
  * J 型
    * 轉換成該型編碼

##### 資料結構

* 運算碼表(Op Table)
  * 儲存指令與代碼的配對表
  * 通常使用雜湊表格

* 符號表(Symbol Table)
  * 儲存符號與位址的配對表
  * 通常使用雜湊表格  

# 五  

* 目的檔
  * 一種由程式機器碼與資料碼所組成的格式化檔案結構
  * 映像檔:最簡單的目的檔
    * PIC (Position Independent Code)目的碼
  * 組譯時若有外部標記
    * 則必須保留這些標記以代連結時進行處理。
    * 這種保留外部標記的機器碼檔,就稱為目的檔

* 執行檔
  * 目的檔連結完成後,就會輸出可執行檔。
  * Windows
    * 像是test.exe,csc.exe...
  * Linux
    * 像是a.out,test.o...

* 連結器
  * 將許多目的檔連結成一個執行檔的程式

* 載入器
  * 將可執行檔載入到記憶體當中執行的程式。

## 簡單的載入器演算法

* 步驟:

1. 將目的檔載入到記憶體

2. 將程式計數器設為載入起始點

* 檔載入到記憶體後的結果
  * 對於上述的範例而言，直接將整塊目的檔搬入記憶體即可

## 具有交互引用的C語言程式

* stack,top等變數有外部引的情況。

* push(),pop()等函數有外部引用的情況

## 分段

1. bss :
   * 是 Block Started by Symbol 的簡稱
   * 是儲存未初始化全域變數的區段。

2. text
   * 內文段(或稱程式段),用來儲存程式的指令碼。

3. data
   * 資料段,用來儲存已初始化的全域變數。

* 說明:通常在目的檔中也會分這些段落。

## 標記

* global
  * 全域標記,可以供外部的程式引用
  * 範例:
    * 變數:global stack, global top
    * 函數:global push,global pop, global main

* extern
  * 外部標記,引用其他程式的標記時使用
  * 範例:
    * 變數: extern stack, extern top
    * 函數 extern push, extern pop

## 連結器的功能

1. 將許多目的檔連結成一個檔案

2. 處理外部引用,進行重定位

## StackType 的組合語言及目的碼

* 本文目的碼中的簡寫
  * B(BSS 段)
  * D(DATA段)
  * T(TEXT 段)

#### 記錄的儲存格式

###### 每種段落有不同的儲存格式

1. T:Text(內文段、程式段)
2. D:Data(資料段)
3. B:BSS(位初始化資料段)
4. M : Modification(重定位記錄)
5. S:Symbol(符號記錄)

* 盡可能用代號,而不是用名稱(字串)
  * 字串名稱儲存在字串表中,在記錄內使用字串代號

#### 字串表

* 在目的檔中,會盡可能儲存記錄代號,而非字串

* 因此,通常會有一個字串表的存在,以便在必要的時候將代號轉換為字串。

## 連結器

###### 將許多個目的檔連結成

* 一個可執行檔

* 函式庫(Library)

* 動態函式庫(DLL)

###### 連結器的動作

1. 消除外部引用,確定外部變數的位址,讓程式盡可能的接近可執行狀態

2. 進行區段合併的動作
   * 內文段(.text)、資料段(.data)與BSS(.bss)段合併

3. 更新符號表與修改記錄

#### 功能

函式庫lib,目的檔obj→連結器linker→函式庫lib,執行檔exe,動態函式庫dll

#### 合併

.text(A)→.text(D)

.data(A)→.data(D)

.bss(A)→.bss(D)

.text(B)→.text(D)

.data(B)→.data(D)

.bss(B)→.bss(D)

.text(C)→.text(D)

.data(C)→.data(D)

.bss(C)→.bss(D)

* 載入器的演算法

  * 主要功能

    * 1. 將各分段載入到記憶體
    * 2. 利用修正記錄修改記憶體內容

    * 3. 設定程式計數器 開始執行

### 連結的範例

1. 消除外部引用.確定外部變數的位

2. 進行區段合併

3. 更新符號表與修改記錄

##### 靜態連結

* 連結器必須將所有使用到的函式庫連結到執行檔中

##### 動態連結

1. 函式庫可以先不需要被連結進來

2. 而是在執行到某函數時,才透過動態連結器尋找並連結函式庫

3. 可以不用入全部的函式庫,以節省記憶體

* 任務

  * 在需要的時候才載入動態函式庫
  * 動態連結(linking)
  * 動態重定位(relocation)

* 優缺點

  * 特性
  * 通常是與位置無關的程式碼(Position Independent Code)
  * 優點
    * 節省記憶體
    * 節省連結時間
    * 可以抽換函式庫
  * 缺點
    * 可能造成『動態連結地獄』(DLL hell)的困境
    * 假如新的函式庫有錯,或者與舊的程式不相容,那麼,原本執行正常的程式會突然出現錯誤,甚至無法使用

* Linux v.s Windows

   * Windows
      * 動態連結檔被稱為DLLs(Dynamic Linking Libraries)
      * 其附檔名通常為.dll
   * UNIX / Linux
      * 動態連結檔被稱為Share Objects
      * 其附檔名通常是.so

* 動態載入

  * 說明:動態載入技術,是允許程式在執行時期,再決定要載入哪個函式庫的技術。

  * 範例
    * 我們可讓使用者在程式中輸入某個函式庫名稱,然後立刻用『動態載入技術』載入該函式庫執行。
    * 這使得程式具有較大的彈性,我們可在必要時呼叫動態載入器,讓使用者決定載入哪些函式庫
### 實務案例(一)GNU連結工具

* GNU的連結工具
  * 主要為d(也可用cc代替c)

* GNU 的目的檔工具
  * objdump:觀察目的檔
  * objcopy:目的檔複製修改
  * nm:符號表列印

### 實務案例(二)目的檔格式

* Linux的目的檔
  * 早期:a.out式
  * 現在:ELF格式

* Windows的目的檔
  * 早期:.com檔案
  * 現在:PE/COFF格式

### 實務案例(三):Linux動態載入技術

* 說明
  * 動態載入技術,是允許程式在執行時期,再決定要載入哪個函式庫的技術。
<html>
<body>
<!--StartFragment--><!DOCTYPE html>

工具 | 工具類型 | 說明
-- | -- | --
gcc | C語言編譯器,GNU C Compiler | 範例:gcc hello.c -o hello.o
as^6 | 組譯器Assembler | 範例:as hello.s -o hello.o  說明:將hello.s組hello.o
Id^7 | 連結器Linker | 範例:Id -o abc.o a.o b.o c.o  說明:將a.o,b.o,c.o成執行檔abc.o
ar | 函式庫製作Archive | 範例:ar -r libabc.a a.o b.o c.o  說明:將ao,b.o,c.o包裝函數庫libabc.a
nm | name mangling^8 目標檔中的符號 | 範例:nm hello.o 說明:看hello.o目標档的符號表
objdump | Object File Dump目標檔傾印 | 範例:objdump -x hello.o 說明:查者目標檔資訊
objcopy | Object File Copy複製/轉換目標檔 | 範例 : objcopy -O binary hello.elf hello.bin  説明:將elf檔轉換為binary檔
strip | Strip去除除錯資訊 | 範例:strip a.o  說明:把a.o當中的字串表與除錯資訊去除
strings | 觀看字串表 | 範例:strings a.o  說明:看a.0檔中的字串表,會顯示符號名稱、分段名稱
Itrace | 追蹤函數呼叫路徑 | 範例:Itrace a.o 說明:追蹤函數呼叫路徑(在Cygwin中沒有)

<!--EndFragment-->
</body>
</html>

![image](MM5.png)  