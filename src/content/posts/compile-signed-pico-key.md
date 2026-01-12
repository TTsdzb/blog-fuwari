---
title: 编译自签名的 Pico FIDO 固件
published: 2026-01-12
description: "本文讲解如何编译一个自签名的 Pico FIDO 固件，并在 BOOTSEL 模式下启用安全启动、锁定设备。"
category: "技术"
tags:
  - "Pico FIDO"
---

:::note[参考文献]
[使用 Pico Keys 自制一个硬件安全密钥](https://blog.lumingze.eu.org/posts/tutorials/picokey)

关于使用与配置原文已经讲得很详细了，本文讲解如何编译一个自签名的 Pico FIDO 固件，并在 BOOTSEL 模式下启用安全启动、锁定设备。
:::

## 准备工作

首先你需要安装 [Raspberry Pi Pico SDK](https://github.com/raspberrypi/pico-sdk) 和 [picotool](https://github.com/raspberrypi/picotool)。Arch Linux 用户可以直接安装 `picotool` AUR 包，其他发行版用户可能需要自行编译，参考文献中已有说明，这里不再赘述。

随后克隆源代码。仓库使用了 Git 子模块，因此需要使用 `--recurse-submodules` 参数；同时这里指定了固件版本为 6.6。

```sh
git clone -b v6.6 --recurse-submodules https://github.com/polhenarejos/pico-fido.git
```

修改 `pico-fido/CMakeLists.txt`，在第 161 行 `pico_add_extra_outputs` 之前添加签名命令。如果你克隆的版本不同，行号可能会有所不同，请自行查找。

```diff
target_link_libraries(pico_fido PRIVATE pico_keys_sdk pico_stdlib pico_multicore hardware_flash hardware_sync hardware_adc pico_unique_id pico_aon_timer tinyusb_device tinyusb_board)
+ 
+ # Signing and hashing
+ pico_sign_binary(${CMAKE_PROJECT_NAME} ${CMAKE_CURRENT_SOURCE_DIR}/ec_private_key.pem)
+ pico_hash_binary(${CMAKE_PROJECT_NAME})
+ pico_set_otp_key_output_file(${CMAKE_PROJECT_NAME} ${CMAKE_CURRENT_LIST_DIR}/otp.json)
+ 
pico_add_extra_outputs(${CMAKE_PROJECT_NAME})

```

从 [RP2350 Hacking Challenge](https://github.com/raspberrypi/rp2350_hacking_challenge) 仓库下载 `enable_secureboot.sh`、`keygen.sh`、`lock_chip.sh` 三个脚本，并添加执行权限。编辑 `lock_chip.sh` 并移除第 23 行（Pico FIDO 不需要这个页）：

```diff
- picotool otp set --raw OTP_DATA_PAGE48_LOCK1 0x101010
+ # picotool otp set --raw OTP_DATA_PAGE48_LOCK1 0x101010
```

## 生成密钥对

运行 `keygen.sh` 使用 OpenSSL 生成一对用于签名的密钥对。当前目录会生成 `ec_private_key.pem` 和 `ec_public_key.pem` 两个文件。将 `ec_private_key.pem` 复制到项目代码中。

```sh
./keygen.sh
cp ec_private_key.pem pico-fido/
```

## 编译固件

```sh
export PICO_SDK_PATH=/usr/share/pico-sdk  # 如果你不是 AUR 包用户，请修改为你的 Pico SDK 路径

cd pico-fido
mkdir build && cd build
cmake .. -DPICO_BOARD=waveshare_rp2350_zero -DVIDPID=Yubikey5 -DENABLE_EDDSA=1
make -j$(nproc)
```

`-DPICO_BOARD=waveshare_rp2350_zero` 指定目标设备型号，请根据实际修改。`-DENABLE_EDDSA=1` 启用实验性的 EdDSA 支持。`-DVIDPID=Yubikey5` 设置 VID 和 PID 预设值用于伪装，也可以用 `-DUSB_VID=0x1234 -DUSB_PID=0x5678` 的形式自定义 VID 和 PID。预设值原仓库和参考文献中都有，不过为了方便这里再列一遍：

- `NitroHSM`
- `NitroFIDO2`
- `NitroStart`
- `NitroPro`
- `Nitro3`
- `Yubikey5`
- `YubikeyNeo`
- `YubiHSM`
- `Gnuk`
- `GnuPG`

编译完成后会在 `build` 目录下生成 `pico_fido.uf2` 固件文件，在源码目录下生成 `otp.json` 文件，后续会用到。现在即可刷写固件并测试功能。

## 启用安全启动

:::warning[三思而后行]
启用安全启动后不可关闭，后续在该设备运行的固件都必须经过同一私钥签名，否则设备将拒绝启动。请确保你已经正确生成并妥善保存好密钥对，否则可能会导致设备变砖。

如果你以后不再使用 Pico FIDO 而想运行自己的项目，需要修改的地方与本文类似。参考 [RP2350 Hacking Challenge 相关说明](https://github.com/raspberrypi/rp2350_hacking_challenge?tab=readme-ov-file#using-the-chip-in-the-future)
:::

首先按住 Boot 按 Reset 将设备进入 BOOTSEL 模式。将生成的 `otp.json` 拷贝到 `enable_secureboot.sh` 所在目录，然后运行该脚本启用安全启动：

```sh
cd ../..
cp pico-fido/otp.json ./
./enable_secureboot.sh
```

运行脚本后输入 `ENABLE` 确认启用。脚本会使用 picotool 将 `otp.json` 写入设备。

:::tip
如果你的 picotool 不在 PATH 中，请自行修改脚本或更改 PATH 环境变量。
:::

## 锁定设备

:::caution[不可逆操作！]
锁定设备后相应调试功能将被禁用，设备将永久绑定到当前的公钥。请确保你已经正确生成并妥善保存好密钥对，否则会导致设备变砖。
:::

进入 BOOTSEL 模式。首先需要确认 `OTP_DATA_PAGE1_LOCK1` 和 `OTP_DATA_PAGE2_LOCK1` 的原有值：

```sh
picotool otp get OTP_DATA_PAGE1_LOCK1
picotool otp get OTP_DATA_PAGE2_LOCK1
```

如果值均为 `0x040404`（某个时间节点后出厂的设备应该都是），需要修改 `lock_chip.sh`，将 第 21~22 行的两个 `0x101010` 改为 `0x141414`。

```diff
- picotool otp set --raw OTP_DATA_PAGE1_LOCK1 0x101010
+ picotool otp set --raw OTP_DATA_PAGE1_LOCK1 0x141414
- picotool otp set --raw OTP_DATA_PAGE2_LOCK1 0x101010
+ picotool otp set --raw OTP_DATA_PAGE2_LOCK1 0x141414
```

运行 `lock_chip.sh` 输入 `PLEASE LOCK` 确认锁定。

```sh
./lock_chip.sh
```
