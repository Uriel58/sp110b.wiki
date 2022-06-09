# 寫C語言注意事項26:56  
* 容易寫出不是自己要的，但沒出錯  
* 寫程式要仔細  
* 語法要注意  
* 有時不能用malloc、realloc、calloc    
## 寫法  
* 淨式  
# CPU0  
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