# 液氧乙醇+向量控制火箭引擎 {title}
## 2025-04-11 {date}
![banner](img/fydp/banner.jpg =100%x*)

 我們滑鐵盧火箭社畢業生每年都會為社團做一個實驗專案。今年身為畢業生一員我們做的是一個帶向量控制的液氧乙醇火箭引擎。
 整個專案的設計在[設計報告](res/img/fydp/FYDP_2025_Final_Report.pdf)裡有。我主要負責的部份有：

## 引擎測試架
我主要設計的部份是一個測試引擎用的的架子。這架得要能抓住一台噴射中的火箭引擎，還要能把引擎噴流往側面導跟測量引擎推力。主框架跟導流版支架是用 SolidWorks Weldments 設計的，然後自己用 MIG 焊起來噴漆。推力測量方面用了兩個荷重元，為了避免線性馬達推拉影響推力數值，引擎的萬向架跟馬達是先裝在一塊鋁板上再接到荷重元上。

導流版的主體用的是我們本來就有的一塊耐火水泥，旁邊又加了些耐火磚來減少往側面噴的高溫噴流。這水泥塊本身就很重所以能在引擎點火時幫忙壓住測試架，然後也因為它很重所以手抬不起來。解決方法就是焊個把手用卡哩卡哩拉到測試架上。再加幾個沙包上去不用擔心我們這5kN的引擎跑掉了。除此以外還有兩條鐵條用來束耐火磚點火時飛來飛去沒什麼用，反正磚頭沒跑掉。
<center>
![thrust stand](img/fydp/thrust-stand.png =60%x*)
</center>

## 向量控制板韌體
引擎是用兩個線性馬達＋兩個正交編碼器交給一顆 PIC16 控制。PIC16 沒有內建的正交編碼計數器，不過我在翻規格書的時候發現它有可變邏輯單元（Configurable Logic Cell CLC）。雖然 CLC 只有一層邏輯閘一層正反器但加上計時器還是做的出兩個半速的正交計數器。我覺得[PIC16 能用純硬體](https://github.com/waterloo-rocketry/tvca_firmware)做到還滿酷的，如果只用中斷的話轉太快會漏掉幾步，而純硬體的話就全都抓的到。
```c
 * Quadrature decoder using CLC 1,2,3,4, TMR 1,3 and SMT 1,2
 *
 * REV-11-1271 has 2048 cycles per revolution requiring 11 bits, so the 8-bit
 * TMR 2,4,6 can't be used. Since each encoder requires 2 timers (one to count
 * up, one to count down), we need 4 timers in total for 2 encoders. Together
 * each encoder uses 2 CLC blocks, one of TMR 1,3,5, and one SMT.
 *
 * The configuation is shown as below, where the encoder count is the
 * difference between TMR and SMT counters.
 *
 *              D1S
 *  ┌─────┐   ┌─────┐     ┌────────────┐
 *  │ENC A├─┬─┤ OR  ├────►│>           │
 *  └─────┘ │ └─────┘     │            │
 *          │   D2S       │            │
 *          │ ┌─────┐     │            │     ┌───┐
 *          │ │ NOT ├────►│D          Q├────►│TMR│
 *          │ └─────┘     │            │     └───┘
 * ┌────────┘   D3S       │            │
 * │          ┌─────┐     │            │
 * │        ┌─┤ OR  ├────►│R           │
 * │        │ └─────┘     └────────────┘
 * │        │   D1S
 * │┌─────┐ │ ┌─────┐     ┌────────────┐
 * ││ENC B├─┴─┤ OR  ├────►│>           │
 * │└─────┘   └─────┘     │            │
 * │            D2S       │            │
 * │          ┌─────┐     │            │     ┌───┐
 * │          │ NOT ├────►│D          Q├────►│SMT│
 * │          └─────┘     │            │     └───┘
 * │            D3S       │            │
 * │          ┌─────┐     │            │
 * └──────────┤ OR  ├────►│R           │
 *            └─────┘     └────────────┘
 *
 * While TMR 1,3,5 has a 16-bit read mode that buffers TMRxH when TMRxL is
 * read, SMT does not have an automatic buffer like this. Therefore an internal
 * pin RB7 is used as SMT window input to manually buffer its count.
```
剩下的控制程序就是 PI 控制 PWM 輸出來補償小角度近似跟引擎重量造成的誤差，效果還算可以。引擎角度在手動指令移動時長這樣：
<center>
![tvc plots](img/fydp/tvc-plots.png =70%x*)
</center>

## 地面支援設備 (Ground Support Equipment GSE)
我們火箭社現有的遠端發射控制系統（Remote Launch Control System RLCS）需要改造一下才能支援新的液態氧低溫管路。原本的控制電路是用來轉電動閥的，現在系統全面換成數量更多的氣動閥得要多裝幾塊板子然後全部改成氣動閥用的信號。同時還要寫測試流程來確保每個閥門跟點火器開關正常，安全狀態正確。免得停電斷通訊漏氣什麼的意外把引擎點燃。

RLCS 的輸入長這樣：
<center>
![RLCS client side](img/fydp/clientside.jpg =80%x*)
</center>

除了電子部份，我也車了些潛水氣瓶奇怪螺紋轉接頭跟冷流測試用的零件。有個好玩的是在球閥的球上鑽孔來確保液氧不會被困在球裡炸開。最後用了碳化鎢銑刀在不把密封面刮傷的狀態下硬鑽透了那顆硬化鋼球。
<center>
![cold flow part 1](img/fydp/coldflow-part1.jpg =45%x*)
![cold flow part 2](img/fydp/coldflow-part2.jpg =45%x*)
![fitting](img/fydp/fitting.jpg =50%x*)
</center>

## 點火影片
Youtube 有不同角度引擎點火。液氧閥被低溫影響的程度比預期多所以引擎在點燃前噴了幾秒的火球，不過最後我們還是成功在引擎擺動時點燃了。
<center>
<iframe width="560" height="315" style="width: 70%" src="https://www.youtube.com/embed/gwy0KF2xjIk?si=UfF2OFRjm_9s61S0" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<iframe width="560" height="315" style="width: 70%" src="https://www.youtube.com/embed/ML8xsMY3EMI?si=uPx5DzlByxAA09xV" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
<iframe width="560" height="315" style="width: 70%" src="https://www.youtube.com/embed/bjASRdKKnOc?si=83Y8eTiPaxpXFiG-" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
</center>

整體來說，我又焊接、機械加工、焊電路板、寫程式、又調控制系統，不愧是機電工程的畢業專題。
