# 需要gcc的環境 
* [MSYS2 MinGW x86](http://www.msys2.org/)    
* [WSL(wsl)](https://docs.microsoft.com/zh-tw/windows/wsl/install)  
* pacman -S gcc  
* ex:$ gcc sum.c -o sum $ ./sum    
# 系統程式
* slideshare 系統程式 cookmit  
1. 系統軟體:程式設計師
  * 試算表、瀏覽器、排版軟體  
2. 系統程式設計:一般大眾  
  * 虛擬機、編譯器、連結器等  
  * 作業、電腦系統相關的程式設計技術  
### 系統層次程式設計  
1. linux  
2. windows  
## 電腦系統相關程式設計主題  
1. 組合語言  
2. C語言  
3. 嵌入式系統  
## 相關關係  
1. 高階語言 -> 編譯器 ->組合語言  
2. 組合語言 -> 組譯器 ->目的碼  
3. 目的碼 -> 連結器 -> 可執行檔  
4. 可執行檔 -> 載入器 -> 記憶體  
5. 開始執行  
# 補充資料
## 一  
$ objdump -d sum.o  

sum.o:     file format pe-x86-64  


Disassembly of section .text:  

0000000000000000 <sum>:  
   0:   55                      push   %rbp  
   1:   48 89 e5                mov    %rsp,%rbp  
   4:   48 83 ec 10             sub    $0x10,%rsp   
   8:   89 4d 10                mov    %ecx,0x10(%rbp)  
   b:   c7 45 fc 00 00 00 00    movl   $0x0,-0x4(%rbp)  
  12:   c7 45 f8 00 00 00 00    movl   $0x0,-0x8(%rbp)  
  19:   eb 0a                   jmp    25 <sum+0x25>  
  1b:   8b 45 f8                mov    -0x8(%rbp),%eax  
  1e:   01 45 fc                add    %eax,-0x4(%rbp)  
  21:   83 45 f8 01             addl   $0x1,-0x8(%rbp)  
  25:   8b 45 f8                mov    -0x8(%rbp),%eax  
  28:   3b 45 10                cmp    0x10(%rbp),%eax  
  2b:   7e ee                   jle    1b <sum+0x1b>  
  2d:   8b 45 fc                mov    -0x4(%rbp),%eax  
  30:   48 83 c4 10             add    $0x10,%rsp  
  34:   5d                      pop    %rbp  
  35:   c3                      retq     

0000000000000036 <main>:   
  36:   55                      push   %rbp  
  37:   48 89 e5                mov    %rsp,%rbp  
  3a:   48 83 ec 30             sub    $0x30,%rsp  
  3e:   e8 00 00 00 00          callq  43 <main+0xd>  
  43:   b9 0a 00 00 00          mov    $0xa,%ecx  
  48:   e8 b3 ff ff ff          callq  0 <sum>  
  4d:   89 45 fc                mov    %eax,-0x4(%rbp)  
  50:   8b 45 fc                mov    -0x4(%rbp),%eax  
  53:   89 c2                   mov    %eax,%edx  
  55:   48 8d 0d 00 00 00 00    lea    0x0(%rip),%rcx        # 5c <main+0x26>  
  5c:   e8 00 00 00 00          callq  61 <main+0x2b>  
  61:   b8 00 00 00 00          mov    $0x0,%eax  
  66:   48 83 c4 30             add    $0x30,%rsp  
  6a:   5d                      pop    %rbp    
  6b:   c3                      retq  
  6c:   90                      nop  
  6d:   90                      nop  
  6e:   90                      nop  
  6f:   90                      nop   
