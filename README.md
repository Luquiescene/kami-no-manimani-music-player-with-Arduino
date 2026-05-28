# 神のまにまに - Arduino 音乐播放器

一个基于 Arduino 的无源蜂鸣器音乐播放器，支持 OLED 屏幕显示歌曲封面。

![Platform](https://img.shields.io/badge/Platform-Arduino-00979D?style=flat-square&logo=Arduino)
![Language](https://img.shields.io/badge/Language-C%2FC%2B%2B-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

## 简介

本项目使用 Arduino 开发板驱动无源蜂鸣器播放《神のまにまに》（神的随波逐流），同时在 OLED 屏幕上显示歌曲封面图片。通过 PWM 调波技术实现音调控制，支持完整的歌曲循环播放结构。

## 功能特性

- 🎵 PWM 调波发声，音准准确
- 🖥️ OLED 屏幕显示位图封面
- 🔁 支持复杂的循环跳转结构
- 📦 代码结构清晰，数据与逻辑分离
- 🔧 易于修改，可扩展其他曲目

## 硬件清单

| 器件 | 规格 | 数量 |
|------|------|------|
| Arduino 主控板 | ESP8266 等 | 1 |
| 无源蜂鸣器 | 3~5V 有源/无源均可 | 1 |
| OLED 屏幕 | 0.96寸 I2C 128×64 SSD1306 | 1 |
| 杜邦线 | 公对母 | 若干 |

## 接线说明

```
Arduino        无源蜂鸣器
   GPIO 1  ────────────  Signal

Arduino        OLED屏幕
   GPIO 4  ────────────  SDA
   GPIO 5  ────────────  SCL
   3V/5V   ────────────  VCC
   GND     ────────────  GND
```

| OLED 引脚 | Arduino 引脚 |
|-----------|-------------|
| SDA | A4 (SDA) |
| SCL | A5 (SCL) |
| VCC | 3V/5V |
| GND | GND |

## 软件依赖

本项目使用以下开源库：

| 库名 | 版本 | 说明 |
|------|------|------|
| [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library) | ≥1.10 | 图形库核心 |
| [Adafruit SSD1306](https://github.com/adafruit/Adafruit_SSD1306) | ≥2.5 | OLED 驱动库 |
| SPI | 内置 | SPI 通信库 |
| Wire | 内置 | I2C 通信库 |

### 库安装方法

在 VS Code 中的 PlatformIO 插件搜索并安装：
- `Adafruit GFX Library` by Adafruit
- `Adafruit SSD1306` by Adafruit

## 使用说明

1. **硬件连接**：按照上述接线图完成电路连接
2. **安装库文件**：安装上述软件依赖
3. **编译上传**：将 `main.cpp` 文件烧录到 Arduino 开发板
4. **启动播放**：打开串口监视器（波特率 9600），发送任意字符开始播放

## 项目结构

```
├── README.md           # 项目说明文档
└── src
    └── main.cpp        # 主程序文件
```

## 代码说明

### 音调编码规则

| 编码值 | 音高范围 | 说明 |
|--------|----------|------|
| `-1` ~ `-7` | 低音 | 对应 C4 ~ B4 |
| `1` ~ `7` | 中音 | 对应 C5 ~ B5 |
| `33` | 中音 2# | 特殊升音 |
| `0` | 休止符 | 无发声 |

### 频率定义

```cpp
int lowTones[8]  = {0, 262, 294, 330, 349, 392, 440, 494};  // 低音频率 Hz
int midTones[8]  = {0, 523, 587, 659, 698, 784, 880, 988};  // 中音频率 Hz
int mid2sTone    = 622;                                      // 中音 2# 频率 Hz
```

### 乐谱数据结构

```cpp
int musicSentenceTones[52][19]  // 音调序列数组
int musicSentenceTime[52][19]   // 时长序列数组（以十六分音符为单位）
```

## 原曲歌词

```
そうさ
是啊
神の まにまに
随神之侧
仰せの ままに
听神之命
誰だって 地球を愛してる
大家都深爱着地球
飲めや 歌えや
喝酒欢歌
どんちゃん 騒ぎ
随意吵闹
たまにゃ そんなのも
偶尔这样子
いいね
也不错呢
そうさ 北も南も
是啊 无论南北
右も 左も
无论左右
なんだかんだ 地球を愛してる
大家都深爱着地球
泥んこ だけど
即使满身污泥
歩いて 行ける
也能前行无阻
ネタ以赴 先は長いさ
未来还有很长的路要走
```

## 注意事项

1. 本项目使用 GPIO 1 作为音频输出，部分 Arduino 板型的串口通信可能受影响
2. 如需更换曲目，只需修改 `musicSentenceTones` 和 `musicSentenceTime` 数组
3. OLED 位图可使用 Image2Cpp 等工具生成

## License

MIT License
