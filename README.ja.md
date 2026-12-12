[English](README.md) | [日本語](README.ja.md)

# UPDI Unbricker (Rev. 4)

## 概要

AVR DD, DU, EA, EB, LAシリーズの7.5V高電圧 (HV) プログラミング、およびモダンATtinyシリーズ (tinyAVR 0/1/2シリーズ) の12V HVプログラミングに対応したUPDI (Unified Program and Debug Interface) 書き込み装置です。
意図的あるいは事故によりUPDIピンの設定を変更してしまい、通常のUPDI書き込み装置で書き込みができなくなってしまったデバイスに対し、HVパルスを注入することで、再度書き込みができるようにします。

UPDI部分の回路は[UPDI Adapter for AE-CH9102F (Rev. 3)](https://github.com/k-takata/PCB_UPDI_for_AE-CH9102F)の回路を基にしており、RTS信号による自動切り替え機能を備えています。


## 対応範囲

| 項目 | 対応状況 | 備考 |
|------|----------|------|
| AVR Dx/Exの7.5V HV UPDI | 対応 | RESETピンへ7.5Vパルスを印加する方式 |
| ATtinyの12V HV UPDI | 対応 | UPDIピンへ12Vパルスを印加する方式 |
| 通常のUPDI書き込み | 対応 | 書き込み装置はSerialUPDIを使用 |
| 動作確認済みデバイス | AVR64DD28, ATtiny1604, ATtiny402等 | README作成時点 |


## 使用したソフトウェア

* KiCad 10.0
* Arduino IDE 2.3.10
  - [megaTinyCore](https://github.com/SpenceKonde/megaTinyCore) 2.6.11


## スイッチとジャンパーの役割

本基板では、4つのスイッチと1つのジャンパーで動作モードを切り替えます。

| 部品 | 役割 | 主要設定 |
|------|------|----------|
| SW1 | HVパルス発生の有効/無効 | OFF = 安全モード, ON = HVプログラミング実行 |
| SW2 | ターゲットへの供給電圧選択 | 5V / 3.3V を選択 |
| SW3 | 本機からターゲットへの給電有無 | ON = 給電, OFF = 外部給電時の重複回避 |
| SW5 | 通信モード選択 | UPDI, UART, または Auto |
| J2 | 書き込み先切替え | FW = ファームウェア書込み, Target = ターゲット書込み |

J2は、ファームウェア書き込み時には FW 側、UPDI書込み時には Target 側に設定します。
「FW」側の状態ではU4へ書き込むための接続になり、「Target」側の状態ではターゲットに対してUPDI通信やHVプログラミングを行います。


## クイックスタート

初回のみ、先に本基板側マイコン (U4) へファームウェアを書き込んでください。

1. J2を**FW**側に設定する。
2. Arduino IDEで`src/updi_unbricker/updi_unbricker.ino`を開き、ボードとChipを適切に選択する。
3. 書き込み装置をSerialUPDIに設定して、U4へファームウェアを書き込む。
4. 書き込み後、J2を**Target**側へ戻す。
5. ターゲットに合わせてJ5/J6のいずれかを接続し、必要に応じてSW2, SW3を設定する。(ターゲットへ本基板から給電するならON)
6. SW1をONにしてHV回路をオンにし、STARTボタンを押してHVパルスを注入する。
7. Arduino IDEで書き込み装置をSerialUPDIに設定し、通常の書き込みを実行する。

詳細手順は「使用方法」を参照してください。


## 安全上の注意

* J5のUPDIピンには12VのHVパルスが出力されます。また、J6のRESETピンには7.5VのHVパルスが出力されます。ターゲット回路の耐圧・保護回路を必ず確認してください。
* 外部電源でターゲットを給電している場合は、SW3をOFFにして二重給電を避けてください。
* HV実行時はJ3を未接続にする構成を推奨します。
* 初回はターゲット基板ではなく、可能ならチップ単体や最小構成で動作確認してください。


## 回路図

[![schema](images/schema-rev4.png)](images/schema-rev4.pdf)


## 基板パターン図

![PCB pattern](images/pcb-pattern-rev4.png)


## 部品表

| Reference |個数|値    | 説明 |
|-----------|----|------|------|
|C1,C4      |   2|10μF |1608M|
|C2         |   1|22μF |2012M, ≧10V|
|C3,C6      |   2|0.1μF|1608M|
|C5         |   1|10μF |2012M, ≧25V|
|C7         |   1|33pF  |1608M|
|D1,D3-D5   |   4|[BAT43WS](https://jlcpcb.com/partdetail/hongjiacheng-BAT43WS/C7502693)|(あるいは[SD103AWS](https://jlcpcb.com/partdetail/hongjiacheng-SD103AWS/C7420360)) 小信号ショットキーダイオード、SOD-323|
|D2         |   1|[BZT52C5V6](https://jlcpcb.com/partdetail/hongjiacheng-BZT52C5V6/C19077402)|5.6Vツェナーダイオード、SOD-123、過電圧保護用 (\*1)|
|D6         |   1|[1N5819WS](https://jlcpcb.com/partdetail/GuangdongHottech-1N5819WS/C191023)|ショットキーダイオード、SOD-323, ≧300mA|
|D7         |   1|[BZT52C3V6](https://jlcpcb.com/partdetail/hongjiacheng-BZT52C3V6/C19077397)|(あるいは[MM1Z3V6](https://jlcpcb.com/partdetail/hongjiacheng-MM1Z3V6/C22379457)) 3.6Vツェナーダイオード、SOD-123、LED (D8)に合わせて値は適宜調整 (3.0 - 3.6V) (\*2)|
|D8         |   1|[NCD0805R1](https://jlcpcb.com/partdetail/85425-NCD0805R1/C84256)|赤色LED、2012M、VDD電圧インジケーター|
|D9         |   1|[KT-0805G](https://jlcpcb.com/partdetail/Hubei_KENTOElec-KT0805G/C2297)|緑色LED、2012M、VDD電圧インジケーター|
|D10        |   1|[BZT52C7V5](https://jlcpcb.com/partdetail/hongjiacheng-BZT52C7V5/C19077405)|7.5Vツェナーダイオード、SOD-123 (\*3)|
|D11        |   1|任意  |5.6Vツェナーダイオード、DO-41 (\*1)|
|D12        |   1|任意  |3.6Vツェナーダイオード、DO-35 (\*2)|
|D13        |   1|任意  |7.5Vツェナーダイオード、DO-41 (\*3)|
|D14        |   1|[KT-0805Y](https://jlcpcb.com/partdetail/Hubei_KENTOElec-KT0805Y/C2296)|黄色LED、2012M、HVインジケーター|
|F1         |   1|[SMD1206P050TF](https://jlcpcb.com/partdetail/21511-SMD1206P050TF/C20799)|(あるいは[MF-NSMF050-2](https://akizukidenshi.com/catalog/g/g115300/)) リセッタブルヒューズ 0.5A、3216M|
|J1         |   1|[TYPE-C16PIN](https://jlcpcb.com/partdetail/SHOUHAN-TYPEC16PIN/C393939)|(あるいは[5077CR-16-SMC2-BK-TR](https://akizukidenshi.com/catalog/g/g114356/)) USB Type-Cレセプタクル|
|J2         |   1|      |ピンヘッダー 1x3、書き込み先切り替え用|
|J3         |   1|      |[L型ピンソケット 1x6](https://akizukidenshi.com/catalog/g/g109862/)、TTLシリアル接続用|
|J5         |   1|      |ピンソケット 1x3、ATtiny UPDI接続用|
|J4         |   1|      |ピンヘッダー 1x3、RTS/DTR切り替え用|
|J6         |   1|      |ピンソケット 1x4、AVR Dx/Ex UPDI接続用|
|J7         |   1|      |ピンヘッダー 1x4、ファームウェア書き込み用 (\*4)|
|L1         |   1|[DFE322512F-100M=P2](https://jlcpcb.com/partdetail/1423957-DFE322512F_100MP2/C1333678)|10μH, ≧300mA|
|(Q1,Q2)    |   -|-    |欠番|
|Q3,Q6,Q8   |   3|[BSS138](https://jlcpcb.com/partdetail/hongjiacheng-BSS138/C7420339)|Nch MOSFET|
|Q5,Q7      |   2|[BSS84](https://jlcpcb.com/partdetail/hongjiacheng-BSS84/C7420340) |Pch MOSFET|
|Q4         |   1|[AO3401A](https://jlcpcb.com/partdetail/Alpha_OmegaSemicon-AO3401A/C15127)|(あるいは[SSM3J332R](https://akizukidenshi.com/catalog/g/g115985/)) PchパワーMOSFET|
|R1,R15     |   2|470Ω |1608M|
|R2,R3      |   2|5.1kΩ|1608M|
|R4         |   1|100kΩ|1608M|
|R5         |   1|220Ω|1608M|
|R6-R8,R16-R20| 8|10kΩ |1608M|
|R9         |   1|2.7kΩ|1608M、LED (D14)に合わせて値は適宜調整|
|R10        |   1|470kΩ 1% |1608M (\*5)|
|R11        |   1|10MΩ 1% |1608M (\*5)|
|R12        |   1|51kΩ 1%|1608M (\*5)|
|R13        |   1|220Ω |1608M、LED (D8)に合わせて値は適宜調整 (47 - 220Ω)|
|R14        |   1|15kΩ |1608M、LED (D9)に合わせて値は適宜調整|
|SW1-SW3    |   3|[SS-12D00G3](https://akizukidenshi.com/catalog/g/g115707/)|スライドスイッチ 1回路2接点 基板用|
|SW4        |   1|      |プッシュスイッチ 6mm、STARTボタン|
|SW5        |   1|[MSS23D18](https://aliexpress.com/item/4000697177928.html)|スライドスイッチ DP3T|
|U1         |   1|[CH340K](https://jlcpcb.com/partdetail/WCH_Jiangsu_Qin_Heng-CH340K/C968586)|([AliExpress](https://aliexpress.com/item/1005006003024628.html)) USBシリアル変換IC|
|U2         |   1|[AMS1117-3.3](https://jlcpcb.com/partdetail/Advanced_MonolithicSystems-AMS1117_33/C6186)|(あるいは[LM1117GS-3.3](https://akizukidenshi.com/catalog/g/g116989/)) 3.3Vレギュレーター|
|U3         |   1|[74LVC1G3157](https://jlcpcb.com/partdetail/JSMSEMI-SN74LVC1G3157DBVRJSM/C44512789)|([AliExpress](https://aliexpress.com/item/4000580902520.html)) アナログスイッチ (SPDT)、SOT-23-6|
|U4         |   1|[ATtiny402-SSNR](https://jlcpcb.com/partdetail/MicrochipTech-ATTINY402SSNR/C616056)|あるいは[ATtiny412-SSNR](https://jlcpcb.com/partdetail/MicrochipTech-ATTINY412SSNR/C1337190) ([AliExpress](https://aliexpress.com/item/1005004626533107.html))|
|U5         |   1|[TPS61040DBVR](https://jlcpcb.com/partdetail/TexasInstruments-TPS61040DBVR/C7722)|ステップアップコンバーター|

(\*1) D2またはD11のどちらか一方を実装する。  
(\*2) D7またはD12のどちらか一方を実装する。  
(\*3) D10またはD13のどちらか一方を実装する。  
(\*4) ピンヘッダーを実装せず、ポゴピンなどを使うようにしてもよい。  
(\*5) R10とR11は並列接続されている。R10∥R11の合成抵抗と、R12の抵抗値の比が8.732になるように調整する。


## UPDI HVプログラミングについて

UPDI (Unified Program and Debug Interface)は、比較的新しいAVRで使われる書き込み方式です。

UPDIには専用のピンを使用しますが、UPDIピンはfuseの設定でGPIOピンに変更することも可能です。しかし、UPDIを無効化してしまうと、次回UPDIで書き込みを行うには特殊な方法でUPDIを有効化する必要があります。そのための方法が高電圧 (HV) プログラミングです。

HVプログラミングには2種類あり、1つはATtinyシリーズで使用されている、UPDIピンに12Vのパルスを与える方式で、もう1つはAVR Dx/Exシリーズで使用されている、RESETピンに7.5Vのパルスを与える方式です。

1. ATtinyシリーズ:  
   パワーオンリセット (POR) から8.8ms以内にUPDIピンに12Vパルス (100μs - 1ms) を与える。  
   PORから時間内にパルスを与えなければ、ピンの機能と干渉する可能性がある。
2. AVR Dx/Exシリーズ:  
   RESETピンに7.5Vパルス (10μs以上) を与えてから65ms以内に有効なUPDIキーを送出する。  
   時間内にUPDIキーの送出まで終わらなければ、自動的にリセットが掛かる。  
   (UPDIキーには、Chip Eraseキー、NVMPROGキー、USERROW-Writeキーの3種類がある。)  
   ATtinyとは異なり、独立したRESETピンが存在し、出力として使用することはできないので、PORからHVパルスまでの時間的制約はない。  
   (本書では「AVR Dx/Ex」にAVR LAシリーズも含みます。LAシリーズも同じHVプログラミング方式 (RESETピンに7.5Vパルス) です。)

本機は安全のため、ATtinyとAVR Dx/Exでは別のコネクターに接続するようになっています。
また処理を簡略化するため、ATtinyとAVR Dx/ExのどちらもPORを行ってからHVパルスを与え、その後、NVMPROGキーを送出するようになっています。PORはAVR Dx/Exには不要ですし、NVMPROGキーの送出はATtinyには不要ですが、悪影響はないはずです。

AVR Dx/Exシリーズの場合、デバイスがロックされているとNVMPROGキーを受け付けない場合があるようです。本機では、STARTボタンを5秒以上長押しすると、Chip Eraseキーを送出し、デバイスを消去することで強制的にロックを解除します。

**UPDI/RESETピンの仕様**

| シリーズ | UPDIピンのGPIO変更 | 該当ピン (UPDI / RESET) | 制御ヒューズ | RESET分離・復旧条件 (HVパルス) |
| :--- | :---: | :--- | :--- | :--- |
| **AVR DA / DB** | **不可** | UPDI専用 / PF6 (RESET) | `SYSCFG0` (`UPDIPINCFG`なし) | 常にUPDIとして動作 (PF6はRESET/GPIO切替可) |
| **AVR DD / DU** | **可能** | PF7 (UPDI) / PF6 (RESET) | `SYSCFG0.UPDIPINCFG = 0` | 復旧には **PF6 (RESET) にHVパルス (≦8.5V)** が必要 |
| **AVR EA / EB** | **可能** | PF7 (UPDI) / PF6 (RESET) | `SYSCFG0.UPDIPINCFG = 0` | 復旧には **PF6 (RESET) にHVパルス (≦8.5V)** が必要 |
| **AVR LA** | **可能** | PF7 (UPDI) / PF6 (RESET) | `PINCFG.UPDIPINCFG = 0` | 復旧には **PF6 (RESET) にHVパルス (≦8.5V)** が必要 |
| **megaAVR 0** | **不可** | UPDI専用 / PF6 (RESET) | `SYSCFG0` (`UPDIPINCFG`なし) | 常にUPDIとして動作 (PF6はRESET/GPIO切替可) |
| **tinyAVR 0 / 1**<br>(全パッケージ) | **可能** | **PA0** (UPDI / RESET / GPIO 共通) | `SYSCFG0.RSTPINCFG[1:0]`<br>・`0x0`: GPIO / `0x1`: UPDI / `0x2`: RESET | **RESET分離不可**。GPIO/RESET設定時は**PA0に12VのHVパルス**で復旧 |
| **tinyAVR 2**<br>(14ピン品) | **可能** | **PA0** (UPDI / RESET / GPIO 共通) | `SYSCFG0.RSTPINCFG[1:0]`<br>・`0x0`: GPIO / `0x1`: UPDI / `0x2`: RESET | **RESET分離不可**。GPIO/RESET設定時は**PA0に9V〜12VのHVパルス**で復旧 |
| **tinyAVR 2**<br>(20・24ピン品) | **可能** | **PA0** (UPDI / RESET / GPIO 共通)<br>**PB4** (代替RESETピン) | `SYSCFG0.RSTPINCFG[1:0]`<br>・`0x3`: **UPDI (PA0) + RESET (PB4)** | **PB4を外部RESETとして分離可能**。PA0変更時はPA0へ9V〜12VのHVパルス印加で復旧 |

**参考資料:**

* [ATtiny202/204/402/404/406 Data Sheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/ATtiny202-204-402-404-406-DataSheet-DS40002318A.pdf) [PDF]  
  "30. UPDI - Unified Program and Debug Interface" や "33. Electrical Characteristics" (33.18. UPDI Timing) などを参照。
* [AVR64DD32/28 Datasheet](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/AVR64DD32-28-Complete-DataSheet-DS40002315.pdf) [PDF]  
  "36. UPDI - Unified Program and Debug Interface" や "38. Electrical Characteristics" (38.5.18. UPDI) などを参照。


## 動作確認済みデバイス

* AVR DD シリーズ
  - AVR64DD28
  - AVR64DD32
* AVR DU シリーズ
  - AVR64DU32
* AVR EA シリーズ
  - AVR64EA28
* AVR EB シリーズ
  - AVR16EB14
* AVR LA シリーズ
  - AVR16LA14
  - AVR32LA32
* tinyAVR 0 シリーズ
  - ATtiny1604
  - ATtiny402
* tinyAVR 1 シリーズ
  - ATtiny412
* tinyAVR 2 シリーズ
  - ATtiny3224
  - ATtiny3226


## 使用方法

### 接続

J1をPCと接続します。

ターゲットとはJ5またはJ6で接続します。
J5はATtiny用のコネクターです。

| Pin | 機能           |
|-----|----------------|
|   1 | VDD (5V/3.3V)  |
|   2 | GND            |
|   3 | UPDI (Max 12V) |

UPDIピンからは12VのHVパルスが出力されます。接続先の回路は、この電圧を耐えられる構成である必要があります。

Rev. 3の基板では、J5でATtinyと通信するために、UPDI_TGTとVDD_TGTの間に10kΩのプルアップ抵抗を追加する必要があります。「ATtiny (J5) 用のプルアップ抵抗」を参照してください。

J6はAVR Dx/Exシリーズ用のコネクターで、[AVR Programming Adapter](https://www.microchip.com/en-us/development-tool/AC31S18A)と同じUPDI v2コネクターです。

| Pin | 機能             | 色 |
|-----|------------------|----|
|   1 | RESET (Max 7.5V) | 白 |
|   2 | VDD (5V/3.3V)    | 赤 |
|   3 | GND              | 黒 |
|   4 | UPDI             | 緑 |

RESETピンからは7.5VのHVパルスが出力されます。接続先の回路は、この電圧を耐えられる構成である必要があります。

J3は一般的な6ピンTTLシリアルコネクターです。J3の6番ピンはJ4にジャンパーピンを挿すことで、RTSまたはDTRのどちらかを選択できます。

| Pin | 機能          | 色 |
|-----|---------------|----|
|   1 | GND           | 黒 |
|   2 | CTS           | 茶 |
|   3 | VDD (5V/3.3V) | 赤 |
|   4 | TxD           | 橙 |
|   5 | RxD           | 黄 |
|   6 | RTS / DTR     | 緑 |

SW1はHVプログラミングを実行するかどうかを選択します。安全のため、通常はOFFにしておくことを推奨します。SW1がON (HVが有効) のとき、黄色のLED (D14) が点灯します。

SW2はターゲットへ供給する電圧と、J3、J5、J6の信号レベルを、5Vまたは3.3Vから選択します。ターゲットが外部電源で動作している場合でも、SW2はターゲットの電圧に合わせて設定してください。

SW3は本機からターゲットへ電源を供給するかどうかを選択します。シルクのON側に倒すと給電し、OFF側に倒すと給電しません。別経路からターゲットへ電源供給中の場合はOFFにしてください。

ターゲットに対して本機から電源を供給する場合は、SW2で供給電圧を選択し、SW3をONにします。供給電圧によってLEDの点灯状況が変わります。3.3Vで緑色、5Vで緑色 + 赤色です。SW3がOFFでターゲットを接続していない場合はLEDは消灯しますが、ターゲットを接続した場合はターゲットからの電源でLEDが点灯します。

SW5は、UPDI書き込みモードとシリアル通信モードを選択します。Autoにするとモードが自動的に選択されます。UPDIにするとUPDI書き込みモード、UARTにするとシリアル通信モードになります。


### ファームウェアの書き込み

#### 通常書き込み

ファームウェアをU4に書き込むには、スイッチやコネクター類は以下のように設定、あるいは接続します。

|部品 | 設定・接続     |
|-----|----------------|
| SW1 | 任意           |
| SW2 | 5V             |
| SW3 | 任意           |
| SW5 | Auto または UPDI |
| J1  | PCを接続       |
| J2  | **FW**         |
| J3  | 未接続         |
| J4  | 任意           |
| J5  | 未接続         |
| J6  | 未接続         |
| J7  | 未接続         |

Arduino IDEで、srcディレクトリ内のスケッチを開きます。  
U4に搭載したAVRに合わせて、ボードとChipを適切に選択します。

|部品| ボード                                  | Chip      |
|----|-----------------------------------------|-----------|
| U4 | megaTinyCore → ATtiny412/402/212/202   | ATtiny402 (またはATtiny412) |

主にATtiny402で動作確認を行っていますが、ATtiny412でも動くはずです。ATtiny2xx はフラッシュメモリーが足りません。

書き込み装置をSerialUPDIに設定して書き込みを行えばファームウェアが書き込まれます。


#### FWのHV書き込み

U4のUPDIピンを無効化してしまい、HVプログラミングによる再設定が必要になった場合は、J7に別のHVプログラマーを接続して復旧することができます。

|部品 | 設定・接続     |
|-----|----------------|
| SW1 | 任意           |
| SW2 | 任意           |
| SW3 | 任意           |
| SW5 | 任意           |
| J1  | 未接続         |
| J2  | **ジャンパーを外す** |
| J3  | 未接続         |
| J4  | 任意           |
| J5  | 未接続         |
| J6  | 未接続         |
| J7  | 別のHVプログラマーを接続 |

12Vパルスの影響を避けるため、J2のジャンパーは外すかTargetの側に接続します。
また、J7以外のコネクターはすべて外します。


### UPDI書き込み

#### 通常モード

スイッチやコネクター類は以下のように設定、あるいは接続します。

|部品 | 設定・接続     |
|-----|----------------|
| SW1 | 安全のためOFF  |
| SW2 | ターゲットに合わせて5Vか3.3Vを選択 |
| SW3 | 通常はON       |
| SW5 | Auto または UPDI |
| J1  | PCを接続       |
| J2  | **Target**     |
| J3  | 未接続/接続    |
| J4  | 任意           |
|J5/J6| どちらかをターゲットに接続 |
| J7  | 未接続         |

SW3は通常はONにしますが、ターゲットに別経路から電源が供給されている場合はOFFにします。  
J3は接続されていても問題ありません。SW5がAutoのとき、UPDIモードとシリアル通信モードはRTS信号により自動的に切り替えられます。

Arduino IDEから、書き込み装置をSerialUPDIに設定すれば書き込みができます。


#### HVプログラミング

スイッチやコネクター類は以下のように設定、あるいは接続します。

|部品 | 設定・接続     |
|-----|----------------|
| SW1 | **ON**         |
| SW2 | ターゲットに合わせて5Vか3.3Vを選択 |
| SW3 | 通常はON       |
| SW5 | Auto または UPDI |
| J1  | PCを接続       |
| J2  | **Target**     |
| J3  | 未接続         |
| J4  | 任意           |
|J5/J6| どちらかをターゲットに接続 |
| J7  | 未接続         |

SW3は通常はONにします。特にATtinyをターゲットにする場合は、ONにして本機から電源を供給するようにする必要があります。  
ターゲットに合わせてJ5/J6のどちらかを接続します。ATtinyであればJ5を、AVR Dx/ExシリーズであればJ6を接続します。J5/J6は、ターゲットの回路がHVに対応していれば問題ありませんが、チップ単体で接続する方が安全でしょう。  
J3は未接続にしておくことを推奨します。

接続した状態で、STARTボタンを押すと、ターゲットのリセットの後、HVパルスとNVMPROGキーの送出が行われ、UPDIが有効化されます。そのあとで通常と同様の手順でArduino IDEから書き込み操作を行えば書き込みができるはずです。

ロックされたAVR Dx/Exシリーズの場合、STARTボタンを5秒以上長押しすると、ターゲットを消去することで強制的にロックを解除できます。

#### エラー通知

UPDIの有効化やチップ消去に失敗すると、処理の終了後にVDD電圧インジケーターのLED (D8/D9) を点滅させて通知します。点滅回数が原因を表します。

| 点滅回数 | 原因 |
|----------|------|
| 1 | UPDIを有効化できませんでした。有効化パルスの後、UPDIラインがHighに戻りませんでした。ターゲットの接続 (J5/J6)、SW1、SW3を確認してください。 |
| 2 | Chip Eraseのキーステータス読み出しに応答がありませんでした。 |
| 3 | ターゲットがChip Eraseキーを受け付けませんでした。 |
| 4 | Chip Erase後のロックステータス読み出しに応答がありませんでした。 |
| 5 | Chip Eraseが時間内に完了しませんでした。 |

注意事項:

* 点滅は、ターゲットの電源をオフ・オンして行うため、ターゲットがリセットされます。SW3がOFFの場合や、ターゲットが外部電源で動作している場合は、LEDは点滅しません。
* 通常のSTART押下 (消去なし) で通知されるエラーは、点滅1回のみです。NVMPROGキーが受け付けられたかは、本機では確認できません。


### シリアル通信

スイッチやコネクター類は以下のように設定、あるいは接続します。

|部品 | 設定・接続     |
|-----|----------------|
| SW1 | 安全のためOFF  |
| SW2 | ターゲットに合わせて5Vか3.3Vを選択 |
| SW3 | 通常はON       |
| SW5 | Auto または UART |
| J1  | PCを接続       |
| J2  | **Target**     |
| J3  | ターゲットを接続 |
| J4  | 用途に応じて選択 |
|J5/J6| 未接続/接続    |
| J7  | 未接続         |

J5/J6は接続されていても問題ありません。SW5がAutoのとき、UPDIモードとシリアル通信モードはRTS信号により自動的に切り替えられます。  
J3の6番ピンの機能はJ4にジャンパーピンを挿すことでRTSかDTRのどちらかを選択できます。


## AVRDUDEの使用例

[AVRDUDE](https://github.com/avrdudes/avrdude/)でヒューズを設定する例を示します。AVRDUDEは、SerialUPDIに対応したv7.0以降が必要です。(ここではv8.1を使用)

今回使用するコマンドは以下のようになります。

```console
> avrdude -c <書き込み装置> -p <デバイス名> -P <ポート名> -b <ボーレート> -v -U <メモリ操作命令>
```

(先頭の `> ` はプロンプトです。入力は不要です。)

書き込み装置は `serialupdi` を指定します。  
デバイス名 (パーツ名) は後述します。  
ポート名は、例えばWindowsであれば `COM8` のようになります。  
ボーレートは `115200` または `230400` などが良いでしょう。それ以上は上手く動かないようです。  
`-v` は詳細表示のためのオプションです。  
メモリ操作命令は後述します。


### AVR64DD28

AVR64DD28のUPDIピンの設定は、SYSCFG0ヒューズのUPDIPINCFGビットで行います。

デバイス名は `-p 64dd28` を指定します。

#### ヒューズ読み込み

SYSCFG0を読むには `-U fuse5:r:-:h` (あるいは `-U syscfg0:r:-:h`) を指定します。
`fuse5` がSYSCFG0を示し、`r` は読み込み、`-` は標準出力、`h` は16進数を意味します。

```console
> avrdude -c serialupdi -p 64dd28 -P COM8 -b 115200 -v -U fuse5:r:-:h
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading fuse5/syscfg0 memory ...
Writing 1 byte to output file <stdout>
0xd9
Leaving NVM programming mode

Avrdude done.  Thank you.
```

SYSCFG0のデフォルト値は0xd0ですが、現在は0xd9が設定されていることが分かります。

#### UPDIピンをGPIOに変更

UPDIPINCFGビット (Bit 4) を1から0に変更し、UPDIピンをGPIOに変更してみます。
`-U fuse5:w:0xc9:m` でSYSCFG0の値を0xc9に変更します。`w` は書き込み、`m` は即値を意味します。

```console
> avrdude -c serialupdi -p 64dd28 -P COM8 -b 115200 -v -U fuse5:w:0xc9:m
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading 1 byte for fuse5/syscfg0 from input file 0xc9
in 1 section [0, 0]
Writing 1 byte (0xC9) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### ヒューズ読み込み (2回目)

再度SYSCFG0ヒューズを読み込んでみます。UPDIピンがGPIOに変更されてしまったため、UPDIのリンクが確立できず、失敗してしまいます。

```console
> avrdude -c serialupdi -p 64dd28 -P COM8 -b 115200 -v -U fuse5:r:-:h
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Error: UPDI link initialization failed
Error: initialization failed  (rc = -1)
 - double check the connections and try again
 - use -b to set lower baud rate, e.g. -b 57600
 - use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### STARTボタンを押下してUPDIピンを復活

STARTボタンを押下すると、一時的にUPDIが使用可能になります。
その状態でUPDIPINCFGビットを1に変更し、UPDIピンを元に戻します。

`-U fuse5:w:0xd9:m` でSYSCFG0の値を0xd9に変更します。

```console
> avrdude -c serialupdi -p 64dd28 -P COM8 -b 115200 -v -U fuse5:w:0xd9:m
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device in NVM programming state, leaving programming mode
Device in reset status, trying to release it
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading 1 byte for fuse5/syscfg0 from input file 0xd9
in 1 section [0, 0]
Writing 1 byte (0xD9) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### ロック・アンロック

Lock Keyレジスターを操作することでデバイスをロックできます。ロックされたデバイスは、UPDI経由でデータを読み出すことはできなくなります。ロックを解除するにはデバイスの消去が必要になります。

まずはLock Keyレジスターの内容を読み取ってみます。`-U lock:r:-:h` を指定します。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading lock memory ...
Writing 4 bytes to output file <stdout>
0x5c,0xc5,0xc5,0x5c
Leaving NVM programming mode

Avrdude done.  Thank you.
```

Lock Keyレジスターは4バイトで、値は `0x5c,0xc5,0xc5,0x5c` になっています。

元の値と違う値を書き込むとデバイスがロックされます。ここでは `0x00` を書いてみます。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:w:0x00:m -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)
Reading 1 byte for lock from input file 0x00
in 1 section [0, 0]
Writing 1 byte (0x00) to lock, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

そのまま、Lock Keyレジスターの内容を読み取ってみましょう。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device is locked
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Error: timeout waiting for device to unlock
Error: unable to enter NVM programming mode: device is locked

AVR device initialized and ready to accept instructions
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: double check chip or use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

デバイスがロックされて、UPDIでデータが読めなくなってしまったため、デバイスのシグネチャーを読むことができず、エラーになってしまっています。

エラーメッセージに書かれているとおり、`-F` オプションを指定して再実行してみます。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v -F
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device is locked
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Error: timeout waiting for device to unlock
Error: unable to enter NVM programming mode: device is locked

AVR device initialized and ready to accept instructions
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Device signature = 00 00 00 (retrying)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Device signature = 00 00 00
Error: invalid device signature
Warning: expected signature for AVR64DD28 is 1E 96 1B
Reading lock memory ...
Error: unable to read byte at address 0x0000
Error: unable to read all of lock (rc = -2)
Leaving NVM programming mode

Avrdude done.  Thank you.
```

デバイスがロックされているため、やはりLock Keyレジスターを読むことはできません。

UPDIでデバイスの読み書きをできるようにするためには、デバイスを消去してアンロックする必要があります。デバイスを消去するには `-e` を指定します。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -e -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device is locked
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Error: timeout waiting for device to unlock
Error: unable to enter NVM programming mode: device is locked

AVR device initialized and ready to accept instructions
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Unlocking the chip and trying again
Device signature = 1E 96 1B (AVR64DD28)
Leaving NVM programming mode

Avrdude done.  Thank you.
```

エラーが表示されているのが紛らわしいですが、そのあと、"Unlocking the chip and trying again" と表示されており、ここでデバイスの消去が行われることで、再びUPDIで読み書きができるようになりました。

Lock Keyレジスターを読んでみると、元の値に戻っているのが分かります。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h
Reading lock memory ...
Writing 4 bytes to output file <stdout>
0x5c,0xc5,0xc5,0x5c

Avrdude done.  Thank you.
```

#### ロックとUPDIピンのGPIOへの変更

デバイスのロックと、UPDIピンのGPIOへの変更を同時に行ってみます。
`-U lock:w:0x00:m` と `-U fuse5:w:0xc9:m` を同時に指定します。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:w:0x00:m -U fuse5:w:0xc9:m -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Chip silicon revision: 1.3

AVR device initialized and ready to accept instructions
Device signature = 1E 96 1B (AVR64DD28)

Processing -U lock:w:0x00:m
Reading 1 byte for lock from input file 0x00
in 1 section [0, 0]
Writing 1 byte (0x00) to lock, 1 byte written, 1 verified

Processing -U fuse5:w:0xc9:m
Reading 1 byte for fuse5/syscfg0 from input file 0xc9
in 1 section [0, 0]
Writing 1 byte (0xC9) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

そのまま、Lock Keyレジスターの内容を読み取ってみましょう。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Error: UPDI link initialization failed
Error: initialization failed  (rc = -1)
 - double check the connections and try again
 - use -b to set lower baud rate, e.g. -b 57600
 - use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

UPDIのリンク確立に失敗しています。

STARTボタンを押して、再度試してみます。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h -v
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR64DD28
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Device is locked
Device in reset status, trying to release it
NVM type 2: 24-bit, word oriented write
Entering NVM programming mode
Error: timeout waiting for device to unlock
Error: unable to enter NVM programming mode: device is locked

AVR device initialized and ready to accept instructions
Error: unable to read signature data for part AVR64DD28 (rc = -3)
Error: double check chip or use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

UPDIのリンクは確立できていますが、デバイスはロックされているのでシグネチャーを読むことができず、エラーになっています。
avrdudeコマンドに `-e` オプションを指定すれば復帰できますが、代わりにSTARTボタンを5秒以上長押しすると、avrdudeコマンドを使わずに本ボード単体でデバイスの消去ができます。

STARTボタンを5秒以上長押しした後に、Lock Keyレジスターを読んでみると元の値に戻っているのが確認できます。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U lock:r:-:h
Reading lock memory ...
Writing 4 bytes to output file <stdout>
0x5c,0xc5,0xc5,0x5c

Avrdude done.  Thank you.
```

デバイスの消去では、ヒューズの設定は消えませんので、UPDIピンの設定はそのままになっています。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U fuse5:r:-:h
Reading fuse5/syscfg0 memory ...
Writing 1 byte to output file <stdout>
0xc9

Avrdude done.  Thank you.
```

UPDIピンの設定を戻すには元の値を書き込む必要があります。

```console
> avrdude -c serialupdi -b 115200 -P COM8 -p 64dd28 -U fuse5:w:0xd9:m
Reading 1 byte for fuse5/syscfg0 from input file 0xd9
Writing 1 byte (0xD9) to fuse5/syscfg0, 1 byte written, 1 verified

Avrdude done.  Thank you.
```


### ATtiny1604

ATtiny1604のUPDIピンの設定は、SYSCFG0ヒューズのRSTPINCFGビットで行います。

デバイス名は `-p t1604` を指定します。

#### ヒューズ読み込み

SYSCFG0を読むには `-U fuse5:r:-:h` を指定します。
`fuse5` がSYSCFG0を示し、`r` は読み込み、`-` は標準出力、`h` は16進数を意味します。

```console
> avrdude -c serialupdi -p t1604 -P COM8 -b 115200 -v -U fuse5:r:-:h
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : ATtiny1604
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 0: 16-bit, page oriented write
Entering NVM programming mode
Chip silicon revision: 0.0

AVR device initialized and ready to accept instructions
Device signature = 1E 94 25 (ATtiny1604)
Reading fuse5/syscfg0 memory ...
Writing 1 byte to output file <stdout>
0xf6
Leaving NVM programming mode

Avrdude done.  Thank you.
```

SYSCFG0のデフォルト値である0xf6が設定されていることが分かります。

#### UPDIピンをGPIOに変更

RSTPINCFGビット (Bit 3:2) を1から0に変更し、UPDIピンをGPIOに変更してみます。
`-U fuse5:w:0xf2:m` でSYSCFG0の値を0xf2に変更します。`w` は書き込み、`m` は即値を意味します。

なお、RSTPINCFGビットを2に変更すれば (SYSCFG0: 0xfa)、UPDIピンはRESETピンになります。

```console
> avrdude -c serialupdi -p t1604 -P COM8 -b 115200 -v -U fuse5:w:0xf2:m
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : ATtiny1604
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 0: 16-bit, page oriented write
Entering NVM programming mode
Chip silicon revision: 0.0

AVR device initialized and ready to accept instructions
Device signature = 1E 94 25 (ATtiny1604)
Reading 1 byte for fuse5/syscfg0 from input file 0xf2
in 1 section [0, 0]
Writing 1 byte (0xF2) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### ヒューズ読み込み (2回目)

再度SYSCFG0ヒューズを読み込んでみます。UPDIピンがGPIOに変更されてしまったため、UPDIのリンクが確立できず、失敗してしまいます。

```console
> avrdude -c serialupdi -p t1604 -P COM8 -b 115200 -v -U fuse5:r:-:h
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : ATtiny1604
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
Error: UPDI link initialization failed
Error: initialization failed  (rc = -1)
 - double check the connections and try again
 - use -b to set lower baud rate, e.g. -b 57600
 - use -F to override this check
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### STARTボタンを押下してUPDIピンを復活

STARTボタンを押下すると、一時的にUPDIが使用可能になります。
その状態でRSTPINCFGビットを1に変更し、UPDIピンを元に戻します。

`-U fuse5:w:0xf6:m` でSYSCFG0の値を0xf6に変更します。

```console
> avrdude -c serialupdi -p t1604 -P COM8 -b 115200 -v -U fuse5:w:0xf6:m
Avrdude version 8.1
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

System wide configuration file is C:\Users\<USER>\AppData\Local\Arduino15\packages\DxCore\tools\avrdude\avrdude_v8.1-released\etc\avrdude.conf

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : ATtiny1604
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 0: 16-bit, page oriented write
Entering NVM programming mode
Chip silicon revision: 0.0

AVR device initialized and ready to accept instructions
Device signature = 1E 94 25 (ATtiny1604)
Reading 1 byte for fuse5/syscfg0 from input file 0xf6
in 1 section [0, 0]
Writing 1 byte (0xF6) to fuse5/syscfg0, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

#### ロック・アンロック

AVR64DD28とほぼ同じため省略します。`-p` オプションの違いには注意してください。

また、ロック制御のレジスターは、Lock Bitsという名前で、サイズは1バイトです。


#### ロックとUPDIピンのGPIOへの変更

AVR64DD28とほぼ同じため省略します。`-p` オプションとSYSCFG0ヒューズの値の違いには注意してください。


### AVR16LA14

AVR LAシリーズを扱うにはAVRDUDE v8.2以降が必要です。ここではv8.3を使用します。

AVR16LA14のUPDIピンの設定は、PINCFGヒューズのUPDIPINCFGビットで行います。

デバイス名は `-p 16la14` を指定します。

#### ヒューズ読み込み

PINCFGを読むには `-U fuse3:r:-:h` (あるいは `-U pincfg:r:-:h`) を指定します。
`fuse3` がPINCFGを示し、`r` は読み込み、`-` は標準出力、`h` は16進数を意味します。

```console
> avrdude -c serialupdi -p 16la14 -P COM8 -b 115200 -v -U fuse3:r:-:h
Avrdude version 8.3
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

User configuration file is not provided/readable

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR16LA14
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 5: 24-bit, page oriented
Entering NVM programming mode
Chip silicon revision: 1.1

AVR device initialized and ready to accept instructions
Device signature = 1E 94 54 (AVR16LA14)
Reading fuse3/pincfg memory ...
Writing 1 byte to output file <stdout>
0x2
Leaving NVM programming mode

Avrdude done.  Thank you.
```

PINCFGのデフォルト値である0x02が設定されていることが分かります。

#### UPDIピンをGPIOに変更

UPDIPINCFGビット (Bit 1) を1から0に変更し、UPDIピンをGPIOに変更してみます。
`-U fuse3:w:0x00:m` でPINCFGの値を0x00に変更します。`w` は書き込み、`m` は即値を意味します。

```console
> avrdude -c serialupdi -p 16la14 -P COM8 -b 115200 -v -U fuse3:w:0x00:m
Avrdude version 8.3
Copyright see https://github.com/avrdudes/avrdude/blob/main/AUTHORS

User configuration file is not provided/readable

Using port            : COM8
Using programmer      : serialupdi
Setting baud rate     : 115200
AVR part              : AVR16LA14
Programming modes     : SPM, UPDI
Programmer type       : serialupdi
Description           : SerialUPDI
NVM type 5: 24-bit, page oriented
Entering NVM programming mode
Chip silicon revision: 1.1

AVR device initialized and ready to accept instructions
Device signature = 1E 94 54 (AVR16LA14)
Reading 1 byte for fuse3/pincfg from input file 0x00
in 1 section [0, 0]
Writing 1 byte (0x00) to fuse3/pincfg, 1 byte written, 1 verified
Leaving NVM programming mode

Avrdude done.  Thank you.
```

残りの例はAVR64DD28とほぼ同じため省略します。`-p` オプションとヒューズの名前と値の違いに注意してください。


## トラブルシューティング

### HV後も書き込みできない

* J2が**Target**側になっているか確認する。
* SW5がAutoまたはUPDIになっているか確認する。  
  もし既にAutoになっているならば、UPDIに変えてみる。あるいは、Arduino IDEでシリアルモニタを開いている場合は閉じてみる。
* Arduino IDEで書き込み装置がSerialUPDIになっているか確認する。
* STARTボタン押下後、時間を空けすぎずに書き込み操作を行う。
* STARTボタン押下後にVDD電圧インジケーターのLEDが点滅する場合は、「エラー通知」を参照する。

### ターゲットが起動しない・不安定

* SW2, SW3の設定を確認し、外部給電と重複していないか確認する。
* GND共通が取れているか確認する。
* J5, J6配線の向きとピンアサインを再確認する。

### ATtiny (J5) と通信できない

* UPDI_TGTとVDD_TGTの間の10kΩのプルアップ抵抗が追加されているか確認する。「ATtiny (J5) 用のプルアップ抵抗」を参照。
* SW2がターゲットの電圧に合っているか確認する。

### HV電圧が心配

* TP2電圧が12V付近 (11.5V以上、12.5V以下) になるようR10, R11, R12を調整する。
* TP3電圧が7.5V付近 (Vdd+2.0V以上、8.5V以下) になるようD10またはD13を調整する。
* 初回はチップ単体または最小構成で評価し、問題がないことを確認してから実機に接続する。


## 回路説明

### 12V発生回路

TPS61040を使用して12Vを発生させています。このICは400mAまでスイッチできますが、今回はそれほど大きな電流を必要としないため、20mA程度を出力できる構成にしています。

R10, R11, R12 による分圧回路では、R10∥R11 の合成抵抗と R12 の比を8.732 (= 12 / 1.233) に近づけるよう調整しています。手持ちの1%抵抗でこの値に近い値になる組み合わせが、470kΩ, 10MΩ, 51kΩの組み合わせだったのでそのようにしています。

出力電圧は、次式で概算できます。

$$
V_{out} = 1.233 \times \left(1 + \frac{R_{top}}{R_{bottom}}\right)
$$

ここで、 $R_{top}$ は R10 と R11 の合成抵抗、 $R_{bottom}$ は R12 です。実際には、分圧比が 8.732 に近くなるように調整し、TP2 が約12Vになるようにしています。R12は、10kΩから200kΩの範囲から選択しています。

抵抗の組み合わせの例:

| R10 | R11 | R12 | $V_{out}$ | Note |
|-----|-----|-----|-----------|------|
|390k | 10M | 43k | 12.00     | E24系列 |
|470k | 10M | 51k | 12.09     | E24系列 |
|680k |  1M | 47k | 11.85     | E6系列  |
|680k | 10M | 75k | 11.70     | E24系列 |
|680k | -   | 75k | 12.41     | E24系列 |
|390k | -   | 43k | 12.41     | E24系列 |
|  1M | 10M |100k | 12.44     |         |

抵抗値の算出には [`scripts/tps61040_resistors.py`](scripts/tps61040_resistors.py) を使用しました。

(参考にRev. 2用のスクリプトも残してあります: [`scripts/mt3608_resistors.py`](scripts/mt3608_resistors.py))


### CH340Kの3.3V動作

CH340Kを3.3V動作させる場合は、データシートではV3ピンをVCCピンに接続するように記載されています。しかし、V3ピンから電流を取り出さないのであれば、0.1μFコンデンサーを接続するだけでも問題ないようです。

参考: [Non-Compliant Use of CH340 V3 Pin: Deep Dive for Engineers](https://www.digikey.com/en/maker/blogs/2025/non-compliant-use-of-ch340-v3-pin-deep-dive-for-engineers)


### UPDIモードとシリアル通信モードの自動切り替え

前述の通り、UPDI部分の回路は[UPDI Adapter for AE-CH9102F (Rev. 3)](https://github.com/k-takata/PCB_UPDI_for_AE-CH9102F)の回路を使用しており、RTS信号による自動切り替え機能を備えています。Rev. 4では、SW5により、自動切り替えを使わずにUPDIまたはUARTに固定することもできます。

シリアル通信中はRTSがアクティブ (low) になり、UPDI通信中はRTSが非アクティブ (high) になることを利用して切り替えを行っています。

一般的には、UPDIモードとシリアル通信モードの切り替えには2回路2接点 (DPDT) スイッチを使うことが多いですが、TxDは接続したままとすることで、1回路2接点 (SPDT) スイッチで切り替えを実現しています。Rev. 2まではディスクリート部品でスイッチを構成していましたが、Rev. 3では、1回路のアナログスイッチICである74LVC1G3157を使用しています。


### VDD電圧インジケーター

LED D8/D9の点灯状況でターゲットのVDDの電圧を判別できるようにしてあります。3.3VならばD9 (緑色) のみが点灯し、5.0VならばD8 (赤色) とD9 (緑色) の両方が点灯します。
部品点数削減のため、ツェナーダイオードと抵抗2本だけの構成になっています。
LEDを変更した場合、Vfに合わせてツェナー電圧や抵抗値を調整しないときれいに光らないのが欠点です。また、5.0Vに比べて3.3VではLEDが少し暗くなってしまうのも考慮すべき点です。


### UPDIの高電圧保護

#### ATtiny

ATtiny (J5) のUPDIデータ線には12Vパルスが掛かりますが、AVR Dx/ExのUPDIデータ線 (UPDI_TGT) や本基板上のATtiny (U4)、USBシリアル変換チップ (U1) には12Vパルスが流れ込まないように保護する必要があります。
一方で、UPDIは双方向の通信が行われますので、通信は通しながら、12Vパルスだけを遮断する必要があります。

今回はNch MOSFET (Q3) を使って、12Vパルスからの保護を行っています。これはNch MOSFETを使用したレベルシフターの応用です。

参考: [ロジックレベルシフトの基礎 | DigiKey](https://www.digikey.jp/ja/blog/logic-level-shifting-basics)

また、Q3が故障した場合に備え、D2 (あるいはD11) とD4で高電圧を吸収するようにしています。

#### AVR Dx/Ex

AVR Dx/Ex (J6) のRESET線には7.5Vパルスが掛かりますが、パルスを与えるとき以外はVDD電圧を与えるだけでよく、通信は不要なので、回路は簡単です。

R7でVDDにプルアップし、D5で逆流を阻止しているだけです。


### ATtiny (J5) 用のプルアップ抵抗

Nch MOSFETを使ったレベルシフター (Q3) は、両側にプルアップ抵抗が必要です。ATtiny側 (UPDI_TINY) は、ターゲットのUPDIピンの内部プルアップでプルアップされます。Rev. 4の基板ではUPDI_TGT側は、R6でVDD_TGTにプルアップしています。

VDDではなくVDD_TGTにプルアップしているのは意図的です。ターゲットの電圧に追従するため、3.3Vのターゲットや外部給電のターゲットでも動作し、本機が給電していないときに、ターゲットの保護ダイオードを経由してターゲットに電流が回り込むこともありません。(VDDにプルアップした場合、ターゲットの電源が切れているときにVDD_TGTが約2Vまで持ち上がりました。)

AVR Dx/Ex (J6) は、ターゲット自身がUPDI線をプルアップするため、この抵抗は無くても動作します。

### 高速シリアル通信 (J3)

CH340Kのデータシートには、120kbpsを超える通信では、MCUのRXピンに2kΩ〜22kΩのプルアップ抵抗を付けることを推奨する記述があります。CH340KのTXDピンは弱いHigh出力で、Highレベルは、内蔵の約75kΩのプルアップ抵抗 (と内蔵ダイオード) だけで保たれているためです。

Rev. 4の基板では、R20でTxDをVDD (CH340Kの電源) にプルアップしてあります。この状態で、2Mbpsのシリアル通信が動作し、U4への書き込みにも影響がないことを確認しました。ただし、ターゲットの電源が切れている間に、ターゲットのRXピンの保護ダイオードを通って、10kΩで約0.3〜0.4mAの電流が流れます。抵抗値を大きくする (最大22kΩ) と、減らせます。

TxDをVDD_TGTにプルアップ (例えば、J3の4番ピンと3番ピンの間に抵抗を追加) しないでください。試したところ、U4への書き込み (J2をFWに設定) ができなくなりました。この原因は、おそらく次のとおりです (データシートと回路図からの推測で、測定による確認はしていません)。TxDはD1とR1を介してUPDI線にもつながっています。U4への書き込み中は、Q4が切れてVDD_TGTが0Vになるため、抵抗によって弱いHigh出力のTxDが約0.1 × VCCまで引き下げられて、実質的にLowになり、D1を介してUPDI線が引き下げられます。

### 3.3V生成回路

本基板では AMS1117 (あるいは LM1117) を使用して3.3Vを生成しています。AMS1117のデータシートでは、出力コンデンサとして22μFのタンタルコンデンサが推奨されていますが、今回は出力コンデンサ (C2) にはMLCCを使用しています。MLCCは、DCバイアスによって実効容量が低下することから、今回は耐圧10V以上のものを使用しています。

MLCCはタンタルコンデンサに比べてESRが低いため、AMS1117が発振する場合もあるようですが、今回はそのような現象は確認できませんでした。もし発振したり、ターゲットの電源を入れた瞬間 (STARTボタンを離したときなど) に、USB接続が一瞬切れるようであれば、次の対策で改善するかもしれません。いずれもこの基板では試していません。

* C2と直列に0.5Ω程度の抵抗を入れる。
* C2をタンタルコンデンサに交換する。
* U2をMLCCで安定して動作するレギュレーターに交換する。
  * 候補: AP2114, LDL1117, AZ1117C, NCP1117, TLV1117LV


## DxCore 1.6.2に関する問題

### 致命的な問題

執筆時点 (2026年9月) の[DxCore](https://github.com/SpenceKonde/DxCore)の最新版である1.6.2には、AVR DDシリーズで使えないという致命的な問題があります。
問題は2つあり、1つはエラーが発生して書き込みできないというもので、もう1つはfuseの設定が間違っていてUPDIピンが無効化されてしまうというものです。

* [On 1.6.2 upload to AVR64DD14 fails with prog.py: error: unrecognized arguments · Issue #629 · SpenceKonde/DxCore](https://github.com/SpenceKonde/DxCore/issues/629)
* [Add missing zero-bit in SYSCFG0 for DD-chips by felias-fogg · Pull Request #638 · SpenceKonde/DxCore](https://github.com/SpenceKonde/DxCore/pull/638)

1つ目の問題だけを直して書き込みを行うと、2つ目の問題により、UPDIでの書き込みができなくなってしまいます。今回このプロジェクト (とその[前身のプロジェクト](https://github.com/k-takata/PCB_avr_dx_unbricker)) を立てたのは、まさにこの問題に対処するためでした。

上記2点を両方修正すれば、AVR DDシリーズでもDxCore 1.6.2が使えるようになります。

具体的には、Windowsであれば、`C:\Users\<USERNAME>\AppData\Local\Arduino15\packages\DxCore\hardware\megaavr\1.6.2` に移動し、`boards.txt` に以下の変更を加えれば良いです。

```diff
--- boards.txt.orig
+++ boards.txt
@@ -1209,7 +1209,7 @@
 avrdd.bootloader.wdttimeotbits=0000
 avrdd.bootloader.BODCFG=0b{bootloader.bodlevbits}{bootloader.bodmodebits}
 avrdd.bootloader.updipinbit=1
-avrdd.bootloader.SYSCFG0=0b110{bootloader.updipinbit}{bootloader.resetpinbit}0{bootloader.eesavebit}
+avrdd.bootloader.SYSCFG0=0b110{bootloader.updipinbit}{bootloader.resetpinbit}00{bootloader.eesavebit}
 avrdd.bootloader.SYSCFG1=0b000{bootloader.mviobits}{bootloader.sutbits}
 avrdd.bootloader.CODESIZE=0x00
 avrdd.bootloader.BOOTSIZE=0x01
@@ -1227,8 +1227,8 @@
 avrdd.upload.maximum_data_size=0
 # The maximum size and data size attributes are overridden by the selected chip. If you are avoiding specifying that somehow, there is no hope of anything working, so don't do that.
 # Each top-level entry supports at least a dozen parts with varying memory constraints.
-avrdd.program.serupdifuse5="-Ufuse5:w:{bootloader.SYSCFG0}:m"
-avrdd.program.avrdudefuse5=5:{bootloader.SYSCFG0}
+avrdd.program.avrdudefuse5="-Ufuse5:w:{bootloader.SYSCFG0}:m"
+avrdd.program.serupdifuse5=5:{bootloader.SYSCFG0}
 
 
 #----------------------------------------#
```

この修正は、ボードマネージャでDxCoreを更新したり再インストールすると上書きされてしまうため、そのような場合には修正を再適用する必要があります。

DxCore 1.6.xの新機能 (例えばAVR DUシリーズへの対応) が必要なのであれば、修正版がリリースされるまではこの方法で対処してください。新機能が不要であれば、DxCore 1.5.11を使う方がお勧めです。


### その他の問題

DxCore 1.6.2には、書き込みができない致命的な問題の他にもいくつか問題が見つかっています。

特に影響が大きいと思われるのは、`analogReference()` が動かないために `analogRead()` が正しく動かないという問題です。詳細は [fix analogReference() by wke67 · Pull Request #643 · SpenceKonde/DxCore](https://github.com/SpenceKonde/DxCore/pull/643) を参照してください。


## 変更差分

### Rev. 4

Rev. 4での変更点は以下の通りです。

* Q3のUPDI_TGT側にプルアップ抵抗 (R6) を追加。(ATtiny用)
* C2を10μFから22μFに変更。(3.3VでUSB接続が切れる問題の修正。)
* 高速シリアル通信用にR20を追加。
* HVインジケーター (D14) を追加。
* 通信モード選択スイッチ (SW5) を追加。
* TPS61040周辺のGNDパターンを改善。

### Rev. 3

Rev. 3での変更点は以下の通りです。

* ステップアップコンバーターをMT3608LからTPS61040に変更。(JLCPCBのPromotional Extended部品)
* アナログスイッチをディスクリート部品から74LVC1G3157に変更。

既知の問題:

* Q3のUPDI_TGT側にプルアップ抵抗がありません。ATtinyと通信するには、UPDI_TGTとVDD_TGTの間に10kΩの抵抗を追加してください。D4のアノード (2番ピン、UPDI_TGT側) とQ4の3番ピン (VDD_TGT) の間にはんだ付けします。「ATtiny (J5) 用のプルアップ抵抗」を参照。
* 3.3Vのとき、ターゲットの電源を入れた瞬間にUSB接続が切れることがあります。C2を10μFから22μFに変更してください (耐圧10Vの1608MサイズのMLCCで確認しました)。「3.3V生成回路」を参照。

任意の改造: 高速なシリアル通信に対応するには、Q3の1番ピン (VDD) とD1のカソード (TxD) の間に10kΩの抵抗を追加してください。「高速シリアル通信 (J3)」を参照。

### Rev. 2

Rev. 2での変更点は以下の通りです。

* PCBA用にダイオード、抵抗、コンデンサーを表面実装部品に変更。  
  (スルーホール部品は手で実装することを想定)
* 部品点数の削減のため、ステップアップコンバーターをMC34063AからMT3608Lに変更。
* 基板サイズを75%に縮小。


## 完成品

Rev. 1:  
[![完成品 Rev. 1](images/unbricker-thumb.jpg)](images/unbricker.jpg)

Rev. 2:  
[![完成品 Rev. 2](images/unbricker-rev2-thumb.jpg)](images/unbricker-rev2.jpg)

Rev. 3:  
[![完成品 Rev. 3](images/unbricker-rev3-thumb.jpg)](images/unbricker-rev3.jpg)

Rev. 4:  
[![完成品 Rev. 4](images/unbricker-rev4-thumb.jpg)](images/unbricker-rev4.jpg)


## License

CC0


## 参考プロジェクト

UPDI HVプログラミングに対応したプロジェクトや参考情報へのリンクです。

### ATtiny専用

12V系HVプログラミングに対応したプロジェクトはかなりたくさんあります。以下はその一部です。(ただし、POR後、規定時間内にHVパルスを与えるようになっているものはあまり多くありません。これをパワーサイクルHV (PCHV) と呼ぶ人もいます。)

* [todopapa/UPDI_HV_WRITER-w-RESET: This is a new AVR ATTINY series UPDI programmer with HV pulse injection avility on power on reset timing.](https://github.com/todopapa/UPDI_HV_WRITER-w-RESET)
* [DIY Arduino Nano HV UPDI Programmer - Electronics-Lab](https://www.electronics-lab.com/diy-arduino-nano-hv-updi-programmer/)
* [UPDI HVP のための 12V を得る方法の試行 | シャポログ](https://blog.shapoco.net/2025/0308-updi-hvp-with-ae-ch340e/)
* [Dlloydev/Updi-Key: This DIY open source hardware connects inline with any UPDI programmer to provide a HV UPDI programming solution for tinyAVR® 0/1/2 series MCUs. Compatible with UPDI programmers that operate with jtag2updi, avrdude, pyupdi, MPLAB X IDE, MPLAB X IPE, PlatformIO and Arduino IDE using any target voltage from 3 to 5V.](https://github.com/Dlloydev/Updi-Key)
* [Create a 12V version of microUPDI · Issue #3 · MCUdude/microUPDI](https://github.com/MCUdude/microUPDI/issues/3)
* [UPDI High-Voltage programmer](https://avdweb.nl/arduino/attiny3217/hv-programming) -- Simple UPDI high voltage pulse generator

### ATtiny / AVR Dx/Ex 両対応

* [\[MULTIX UPDI4AVR Programmer\] modernAVR世代専用HV対応プログラム書込器 | 朝日薫 / K.Sato](https://askn37.github.io/product/UPDI4AVR/)
* [PICerFT](http://einstlab.web.fc2.com/PICerFT/PICerFT.html)

### その他

* [IMPLEMENTING UPDI FROM SCRATCH – www.CodeRancher.Us](https://www.coderancher.us/series/implementing-updi-from-scratch/) -- UPDIに関する詳しい解説
