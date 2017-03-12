# Xilinx Zynq 7000 系統晶片設計實習
###### tags: `xilinx` `zynq 7000` `zynq board` `SoC` 
:::info
test
:::
## 第一章 硬體篇 ( FPGA )
* 電腦可以分為兩種用途， GP 與 SP ， 
    * 一般的使用者，使用的大部分都是 x86 的電腦 ==> GP
    * 特殊的用途，則會使用 ASIC 特殊的硬體 ==> SP
![](https://i.imgur.com/tQS557a.png)

* AMBA 匯流排 又可以分為 
    * AHB 、 AXI  : 連接高速矽智財 ( 包含 CPU ) 之間的介面
    * APB : 連接慢速周邊 與 矽智財的主要介面
    * ASB : 目前不使用
* 其中，以 AHB、APB、AXI 為主流
![](https://i.imgur.com/smqWLGy.png)

* CPU透過AXI BUS 以及 Register 與 FPGA硬體周邊溝通
    * PL : Program Logic FPGA
    * PS : 軟體
    * GP : General Propose
    * LP DDR2 : Lower Power
![](https://i.imgur.com/35m4kOz.png)
![](https://i.imgur.com/ugr5zdD.png)

### 開發工具之間的關係
![](https://i.imgur.com/NBUcGjh.png)

* 課本的內容
    * P1-29 程式碼
```clike=
architecture IMP of user_logic is
  signal led_in : std_logic_vector(31 downto 0);
...
...

begin
  led <= led_in (31 downto 24);
    process(Bus2IP_Clk)
  begin
        if Bus2IP_Clk'event and Bus2IP_Clk = '1' then
            led_in <= led_in + '1';
        end if;
  end process;
```
  
* 程式碼說明 :
 第3行 宣告 led_in 為 32bits 的暫存器

* 從 XPS 的平台當中，查看 實作的 FPGA 硬體的 系統CLK 是多少
![](https://i.imgur.com/BZ2NKcH.png)
![](https://i.imgur.com/1ied20Z.png)
![](https://i.imgur.com/2ZFpdWD.png)
![](https://i.imgur.com/1ESQRE0.png)


### Zynq 7000 開機設定
* ZYNQ BOARD 的 開機設定，在JP7的位置上 ，需要接到 VCC，開啟來自FPGA的系統時脈，接到GND 開啟SOC的系統時脈

![](https://i.imgur.com/p3gwty8.jpg)

* 本章節實驗
CPU 透過 AXI BUS 可以與 FPGA 溝通，目前 FPGA 板子上 是 LED上數計數器
![](https://i.imgur.com/Ec3HJSN.jpg)
![](https://i.imgur.com/PwIgZfc.jpg)


## 第二章 軟體驗證 ( SDK )
### 補充說明
* 除了IP本身的設計之外，另外著重於系統整合的部分。
* 硬體的專案匯入到 軟體，軟體的驅動程式(溝通介面)，才會知道如何與軟體溝通
* xml 檔，方便來看接腳的Address
    * Address Map for processor ps7_cortexa9
    * ps7_uart_1 0xe0001000 0xe0001fff
    * ..
    * ..
* GDB ( GNU Compiler GCC )
    * GNU DeBugger
* FSBL ( First Stage Boot Loader)

* 嵌入式系統
    * 硬體錯誤 查硬體電路 
    * 寫到 BISO ，位置線 ROM 讀資料，開機
    * GPIO 位置
 
* 程式應該寫在 ROM的哪個位置
    * arm 8051 0x0000
    * X86 0x3fffffff
    * power PC 0x100
    * RESET 後 第一個指令 是 JUMP
    * ARM JUMP 叫做 Branch
* ROM的安排
![](https://i.imgur.com/twdSG5Z.png)



### 開機BIOS 要做哪些事情
* 一、watchdog timer 
* 二、PLL clock 設定好，目前在 ROM裡面執行， 讀寫 IO才不會有問題
* 三、power 省電設定
* 四、初始化記憶體 FLASH ROM 、RAM 重心定義
* 五、RAM 的存取時間、讀取寫入的速度設定
* 六、主記憶體的 cycle time latency refresh 讀幾筆
* 七、用到記憶體的周邊，initial Stack
* 八、中斷服務程式，context switch ，把現在的狀態存取到 STACK

#### copy 的副程式，FSBL 如下圖，copy 到 主記憶體 就叫做 FSBL
以前沒有作業系統
FLASH的程式，copy到 主記憶體裡面，BootLoader，呼叫副程式 
![](https://i.imgur.com/AjCUDrg.png)


#### SOC 出廠會有  BSP ( Borard Support Project/Package/Program )
* BSP 會有含 驅動程式
* linux 3.0 以後，用 device tree ，不用再重新compiler ，速度加快很多
* BOOT.BIN 
* elf  執行連結檔

### 本章節實驗

![](https://i.imgur.com/NMvwhiq.png)
![](https://i.imgur.com/l2BvHEm.png)
* 利用 SDK產生的 boot.bin 檔，複製到SD卡 以後，
    * FPGA板子必須先斷電以後，再插入SD卡
    * SDK產生的 boot.bin 檔 必須要是 boot.bin 這個命名方式
![](https://i.imgur.com/nPOID48.png)
* 在課本中，P2-9頁
    * 設定 JTAG Settings ---> Type : 選擇 Auto
![](https://i.imgur.com/HCdWM3p.png)
### 課本小細節 - Create Zynq Boot Image
![](https://i.imgur.com/2QBfPLF.png)
![](https://i.imgur.com/fWHuMLj.png)
![](https://i.imgur.com/EywRwxM.png)


## 第三章 設計 IPIF的驅動程式


### 補充說明 - 架構圖
* memory = mapped I/O
    * Port = 有位置的暫存器
    * (*0x1234) = value ; 
    * read_data = (*0x1234);
    * *0x1234 不是 I/O 的 Address ， 是 Memory 的 Address
![](https://i.imgur.com/LyM12dJ.png)


### 補充說明 - 開機初始化設定

備註 :  linux 非 RTOS ， linux 是 先到先執行、副程式都會做 content switch

* 初始化時，必須先全部關掉 中斷向量表，避免雜訊觸發
中斷 master
緩衝器 、記憶體 準備好

* 中斷服務程式
安裝中斷向量表，把中斷服務程式放到一個表，準備好
設定 DMA controler
SDRAM 
送資料過來
透過DMA 再丟給 DDR control

* 發生中斷
收到封包
搬到記憶體裡面去
max 成 檢察是不是 我的 address

----------
* 程式碼說明
    * 第三行 :  stmfd 把會用到的 Register 存起來
第四行 :  INTOFFSET 的值，載入到 r9 Register
第五行 :  讀取 r9 Register 的值
第六行 :  HandleEINT0 的值，載入到 r8 Register  ==> 中斷向量起始點
        * r8 : 中斷向量表起史位置 vector 0
r9:  15
r8 = r8 + r9 *4
從 0出發 往下 第15個格子 ，每個格子 4 bytes ，中斷向量的服務程式的 位置
```clike=
void isr()
{
}

vector table 
0     other()的指標
1     ...
2     ...
..    ...
15    isr()的指標
```
* 寫法一
![](https://i.imgur.com/RGFXoKJ.png)
* 寫法二
![](https://i.imgur.com/OoM5Gt2.png)
* 中斷向量表
![](https://i.imgur.com/vSCCybW.png)

### 驅動程式 Driver 的觀念
* initialization
    * 初始化，GIC 中斷控制器
        * 停/mask Interrupt
        * 清除未處理的 Interrupt (pending interrupt)
    * 安裝中斷
        * 把 ISR() -> Vector table Exception
    * 準備 buffer 、DMA、TX() 
        * TX() : 把要傳的的 Data (e.g. packet) 寫到 Tx Buffer (ring buffer) 
            * (可選擇)關閉中斷
if( TX硬體閒著) (輪船-周邊)
丟給他做 (搬上輪船)
else
把 data 寫到 Tx Buffer (先放到倉庫，再等 輪船有空，再請人搬進去輪船)(DMA做)

        * TX_ISR() : 在上次完整Tx 完成之後觸發，表示 buffer 已空 (目的 為下一次 TX 做準備) (又稱做DMA的 TX中斷)
1.(可選擇)關閉中斷
2.填滿buffer 為下一次做準備
3.設定 DMA & enable DMA

* 若沒有DMA ，搬資料的部分要自己做
若外部的周邊有 buffer ，則要 從SOC 的buffer 傳給 外部周邊的buffer 並通知產生中斷

![](https://i.imgur.com/lQ3tZBH.png)
![](https://i.imgur.com/lrhcBLF.png)
![](https://i.imgur.com/tcxddjT.png)

### 本章節實驗
SoC Chapter 3 Design IPIF driver - mini Uart   

[實驗影片連結](https://www.youtube.com/watch?v=ONgOB8xCCWc&feature=youtu.be)




