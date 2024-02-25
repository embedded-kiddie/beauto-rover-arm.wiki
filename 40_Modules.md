# 各モジュールの概要（準備中）

## モジュール一覧
|モジュール名                |.cファイル   |.hファイル   |
|----------------------------|-------------|-------------|
|[GPIO]                      |[src/gpio.c] |[inc/gpio.h] |
|[タイマー]                  |[src/timer.c]|[inc/timer.h]|
|[A/D変換]                   |[src/adc.c]  |[inc/adc.h]  |
|[PWMモーター制御]           |[src/pwm.c]  |[inc/pwm.h]  |
|[ウォッチドッグタイマー]    |[src/wdt.c]  |[inc/wdt.h]  |
|[パワーマネジメントユニット]|[src/pmu.c]  |[inc/pmu.h]  |
|[USBシリアル通信]           |[src/sci.c]  |[inc/sci.h]  |
|[システムクロック]          |[src/clk.c]  |[inc/clk.h]  |
|[バックグラウンド演奏]      |[src/play.c] |[inc/play.h] |
|[ライントレース]            |[src/trace.c]|[inc/trace.h]|
|動作例、ライントレースの起動|[src/main.c] |N/A          |

[GPIO]:https:/www.github.com
[src/gpio.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/gpio.c
[inc/gpio.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/gpio.h

[タイマー]:https:/www.github.com
[src/timer.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/timer.c
[inc/timer.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/timer.h

[A/D変換]:https:/www.github.com
[src/adc.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/adc.c
[inc/adc.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/adc.h

[PWMモーター制御]:https:/www.github.com
[src/pwm.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/pwm.c
[inc/pwm.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/pwm.h

[ウォッチドッグタイマー]:https:/www.github.com
[src/wdt.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/wdt.c
[inc/wdt.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/wdt.h

[パワーマネジメントユニット]:https:/www.github.com
[src/pmu.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/pmu.c
[inc/pmu.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/pmu.h

[USBシリアル通信]:https:/www.github.com
[src/sci.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/sci.c
[inc/sci.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/sci.h

[システムクロック]:https:/www.github.com
[src/clk.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/sys.c
[inc/clk.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/sys.h

[バックグラウンド演奏]:https:/www.github.com
[src/play.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/play.c
[inc/play.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/play.h

[ライントレース]:https:/www.github.com
[src/trace.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/trace.c
[inc/trace.h]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/inc/trace.h

[src/main.c]:https://github.com/embedded-kiddie/beauto-rover-arm/blob/main/src/main.c

--------------------------------------------------------------
## モジュール仕様
### gpio
### timer
### adc
### pwm
### pmu
### wdt
### clk
### sci
### play
### trace


[ON-OFF制御]: https://monoist.itmedia.co.jp/mn/articles/1004/21/news102.html "オンオフ制御によるライントレースに挑戦：ETロボコンではじめるシステム制御（2）（1/2 ページ） - MONOist"

[PID制御]: https://vstone.co.jp/robotshop/blog/archives/1431 "PD制御を使ったらライントレースロボットが驚きの滑らかさに！ ｜ ロボット専門店のスタッフブログ -ロボットとの共存-"
