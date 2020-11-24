# Fitting ICAM to F56 without KCAN3
This guide shows the steps to fit an ICAM to an F56 platform (F39, F4x, F5x, F60) without KCAN3. KCAN3 is only used by ICAM (Reversing Camera), LED headlights and various ECUs associated with hybrid drive. Unless your car already has one of these, chances are the body gateway (ZGW) does not support KCAN3.

I believe PMA/PDC (rear parking sensors) are required.

## Hardware Required
* DIY CAN Gateway - See [here](CAN-Gateway.md#Hardware)
* ENET Cable
* ICAM kit - There is a BMW kit for F4x but no kit for Mini F5x. The parts can however be purchased separately.
* Windows 7/8/10 laptop (64 bit) for E-Sys and ZGW Proxy

## Software Required
* E-Sys. I found that [v3.27.1](https://mega.nz/#!4ZNlEaRZ!Gt4JF77lb3a4goFh1nwBtg7DsP6TETgmkY-QLrh1Wcw) didn't work but [v3.30.1](https://mega.nz/#!SgUHUKKY!jnIkZ67jyMJX_WjBxvtjDoB4Cp1fBF0mLXfuSR6rl3s) did. **Do not use the Token Generator - It contains malware**. [Installation instructions](https://mega.nz/#!H9AlBZKQ!-gkBqTBmYDTe_btjbxWhD4ZjvxpHrvv7kh1WesW1l5g)
* [E-Sys Launcher Pro v2.8.2](http://tokenmaster.blogspot.com/2019/05/e-sys-launcher-pro-282.html)
* PSdZData (only lite required) - See [here](https://www.bimmerfest.com/threads/coding-no-request-latest-software-links.983244/)
* [ZGW Proxy](https://github.com/bill57p9/BMW_ZGW_emulator/releases/tag/v1.0.0) - Information [here](ZGW-Proxy.md)

## 1. Fit ICAM
Follow the BMW instructions to install the ICAM, including power (from PMA/PDC) and FBUS video to your headunit.

Without LED headlights or a hybrid, your car will not have R3 / KCAN3. Instead, connect to KCAN4. On an F46 this is in the left hand side of the boot.

## 2. Build & Fit CAN Gateway
See the [CAN Gateway page](CAN-Gateway.md)

## 3. Connect E-Sys via ZGW Proxy
1. Connect your car to your network/laptop via the ENET cable
2. Connect a battery charger or other shore supply to your car
3. Follow the instructions for [use the proxy](ZGW-Proxy.md#using-the-proxy)
4. Turn ignition on
5. Start E-Sys Launcher and use it to launch E-Sys
6. Click the Connect button in the toolbar
7. When the Open Connection dialog appears, in the Target frame select the latest F056 target that does NOT specify DIRECT, e.g. _TargetSelector: Project=F056_20_07_520_V_004_001_006, VehicleInfo=F056_
8. Click _Connection via Gateway URL_ and enter `tcp://127.0.0.1:6801`, then click the Connect button


## 3. VO Code with E-Sys
FA 3AG needs to be added to your headunit (possibly `HU_ENTRYNAV`) and `PMA/PDC`.

1. In the `Vehicle Order` frame, click _Read_
2. In the `Vehicle Order` frame, click _Save_, choose a sensible filename for the Vehicle Order file and click _Save_.
3. In the `Vehicle Order` frame, click _Edit_
4. In the `Vehicle Order` frame, expand `FA` then `FZAuftrag` then `Type` and finally select `SALAPA-Element`
5. The comma separated list of Vehicle Options will now be displayed in the `SALAPA-Element` frame. Add `3AG` to the list then press _Ctrl-Enter_
6. Click on the Disk icon to save the changes
7. Click the back button (left arrow)
8. When prompted, click _Yes_ to load the changed file
9. In the `Vehicle Order` frame, right click on `FA` and select _Activate FA_
10. In the `SVT Actual` frame, click _Read (ECU)_
11. In the `SVT Actual` frame, click _Save_, choose a sensible filename for the SVT (ECU list) file and click _Save_
13. In the `SVT` frame, **right** click on your headunit ECU (e.g. `HU_ENTRYNAV`) and click _Code_
14. In the `SVT` frame, **right** click on your `PMA` ECU and click _Code_

## 4. Code the ICAM with E-Sys
1. In the `SVT` frame, left click on the `ICAM`
2. In the `KIS/SVT Actual` frame, click _Detect CAF for SWE_
3. In the `SVT` frame, **right** click on the `ICAM` ECU and click _Code_

Finally, disconnect E-sys and turn the ignition off.
