# OnAir SDR 中文版 / OnAir SDR Chinese (Simplified)

> **基于 [OnAir SDR](https://on-air.dev) by Kristijonas Adomaitis** — https://on-air.dev
> 原项目以 **GPL-3.0** 发布,本修改版同样以 GPL-3.0 发布。
> **Based on OnAir by Kristijonas Adomaitis - https://on-air.dev**

---

## 这是什么

[OnAir SDR](https://on-air.dev) 是一款免费开源的 SDR(软件定义无线电)接收软件,支持 410 多种信号模式 —— 电视、广播、飞机、船舶、卫星、业余无线电、物联网等等。

**上游的中文已经做得不错**,但**模式菜单是英文的**。本项目补上缺失的那一层。

---

## 上游的三层 i18n 架构

OnAir 的中文化分三层,**各走各的机制**:

| 层 | 机制 | 上游状态 | 本项目 |
|---|---|---|---|
| **Android 界面标签** | `android/.../res/values-zh/strings.xml` | ✅ 已有 462 条 | — |
| **C++ 侧字符串** | `app/i18n/zh.txt` + `tr()` / `trw()` | ✅ 已有 **16,804 条**(机器翻译) | — |
| **模式名** | `android/.../res/values-zh/modes.xml` | ❌ **缺失** | ★ **本项目补上** |

**模式名不走 `tr()`** —— 它们由 `tools/gen_modes.py` 从桌面端 `mode_table.cpp` 生成到 `res/values/modes.xml` 资源里,是独立的一条路。所以上游那 16,804 条 C++ 翻译覆盖不到它们。

> `app/i18n/README.md`: *"Interface translations (`<code>.txt` catalogs compiled in as text) and i18n.cpp, which parses them."*
>
> `zh.txt` 头部: *"Machine translation; the list of texts still to be reviewed is in `unreviewed/zh.txt`."*

---

## 本项目改了什么

| 文件 | 改动 |
|---|---|
| `android/app/src/main/res/values-zh/modes.xml` | **新增**(29 KB):496 个模式名 + 36 个分组名的简体中文翻译 |

**就这一个文件。** 其余代码零改动。

### 翻译体例

按"专业术语保留英文 + 中文括注"的风格:

```
Analog TV（模拟电视）            ADS-B（广播式自动相关监视）
DTMB（中国地面数字电视）          FT8（业余数字模式）
DJI drones（大疆无人机）          CW（等幅电报/摩尔斯）
AM stereo (C-QUAM)（调幅立体声）   STL link (studio-to-transmitter)（演播室到发射链路）
```

- **协议/制式名**保留英文 + 括注中文
- **中文注解用全角括号** `（）`,与英文内容里的半角括号 `()` 视觉区分
- **单位、制式名、缩写不译**

---

## 直接安装(不想编译)

从 [Releases](../../releases) 下载 `OnAir-SDR-CN-v1.0.0-cn.apk`,装到 Android 手机即可。

| | |
|---|---|
| 包名 | `io.github.adswill.onair.debug` |
| 要求 | Android 9+ (API 28), arm64 |
| 大小 | ~52 MB |
| 签名 | debug 签名 |

⚠️ 与官方版签名不同,**不能覆盖安装**。请先卸载官方版,或与之共存(两个独立应用)。

---

## 自己编译

```bash
# 1. 克隆本仓库
git clone https://github.com/TFC-stu/onair-cn.git
cd onair-cn/android

# 2. 准备环境
#    JDK 21, Android SDK platform 35, build-tools 34, NDK, Gradle 8.x
#    在 android/local.properties 里写: sdk.dir=<你的 Android SDK 路径>

# 3. 复用 libonair.so(从官方 APK 提取,省掉 Rust 全家桶构建)
#    放到 android/app/src/main/jniLibs/arm64-v8a/
#    Gradle 只打包不编译它,见 android/app/build.gradle.kts:
#    "libonair.so is built by tools/build_native.sh ... Gradle only packages it."

# 4. 构建
gradle assembleDebug

# 产物: android/app/build/outputs/apk/debug/app-debug.apk
```

> **为什么要复用 `libonair.so`?**
> 上游的 `libonair.so`(44 MB)是 C++/Rust 解码核心,由 `tools/build_native.sh` 构建,
> 需要 Rust + 27 个 crate + NDK。本项目的改动**只在 Android 资源层**,不涉及 native 代码。
>
> 若想连 C++ 侧的 `app/i18n/zh.txt` 一起重新生成,则需完整构建 `libonair.so`。

---

## 项目结构

```
android/app/src/main/res/
  values/strings.xml        上游:界面标签英文
  values-zh/strings.xml     上游:界面标签中文(462 条)
  values/modes.xml          上游:模式名英文(由 tools/gen_modes.py 生成)
  values-zh/modes.xml       ★ 本项目:模式名中文(496 + 36 条)

app/i18n/                   上游:C++ 侧翻译系统
  i18n.cpp / i18n.h         tr() / trw() 实现
  zh.txt                    上游:中文 16,804 条(机器翻译,部分待校)
  de.txt / fr.txt / ...     其它语言
  unreviewed/               未审校的翻译

tools/
  gen_modes.py              上游:从 mode_table.cpp 生成模式表
  build_native.sh           上游:构建 libonair.so
```

---

## 关于模式名的索引

`Modes.kt` 里存的是**索引**而不是显示名,显示名从 `modes.xml` 资源读取。
所以 `values-zh/modes.xml` 的条目**必须与 `values/modes.xml` 逐条对齐**(包括已删除模式的空占位槽),否则模式名会错位。本仓库的文件已校验对齐:

```
mode_names    中文 496 / 英文 496   ✅
mode_groups   中文 36  / 英文 36    ✅
```

---

## 许可证

- **OnAir SDR**:GPL-3.0,作者 Kristijonas Adomaitis — https://on-air.dev
- **本修改**:GPL-3.0
- 按上游要求保留署名:*Copies and forks keep the credit line: Based on OnAir by Kristijonas Adomaitis - https://on-air.dev*

---

## 免责声明

**仅接收,不发射。** 各国/地区对接收无线电的规定不同,使用者须自行遵守当地法规。
