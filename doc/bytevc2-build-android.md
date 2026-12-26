# Android IJK ByteVC2（bv2C）软解构建说明

> 用于 DsPlayer 的 IJK 内核插件（`ext/plugin_ijk`）arm64 bv2C 支持。
> 分支：`dsplayer/bytevc2-ffmpeg6`，基于 CarGuo `upgrade/android-ffmpeg6-openssl3510`
> （FFmpeg n6.1.7 / OpenSSL 3.5.10 lane，与 ex_so 15.0.0 同源对齐）。
> 本文件与 `hjdhnx/fsplayer` 的 `doc/bytevc2-build-android.md` 同构；
> `tools/bytevc2/` 补丁与 fsplayer、`hjdhnx/libmpv-android-video-build`
> 的 `buildscripts/bytevc2/` 同内容（单一事实源，改一处须同步三处）。

## 基线（全部钉死，见 `init-android-ffmpeg6.sh`）

| 组件 | 来源 | 钉版 |
|---|---|---|
| FFmpeg | CarGuo/FFmpeg | `01c4ac01ced506b2676d4a573caa86fc53e4329a`（n6.1.7 + IJK/MJPEG/HEVC/TLS/RTSP/HLS 补丁） |
| OpenSSL | openssl/openssl | `938b2b47eb2a7c2d12fd0f23aa14b560249883ca`（3.5.10，静态链接） |
| libyuv / SoundTouch | Bilibili | init 脚本内钉 SHA |
| NDK（arm64） | r28c | `28.2.13676358`，API 21，ELF 16 KiB page |
| libbyteVC2dec.so | hjdhnx/fsplayer `tools/bytevc2/` | md5 `3e8abd2b99ec5297fe0105b757090451`，SONAME `libbyteVC2dec.so` |

## 改动清单（相对 CarGuo lane）

1. `tools/bytevc2/` —— bytevc2 补丁全套：`apply.py`（锚点插入、幂等）+
   `bytevc2dec.c` / `bytevc2_api.h` / `bytevc2_nal.c` / `bytevc2_nal.h`。
   二进制 `libbyteVC2dec.so` 不入库，构建时从 fsplayer 仓 raw 下载并校验 md5。
2. `android/contrib/ffmpeg6/arm64.flags` —— 增加 `--enable-decoder=bytevc2`
   （lane 是 `--disable-decoders` + 白名单，不加则解码器不编入）。
3. `android/contrib/compile-ffmpeg6.sh` —— arm64 时：
   init 后跑 `apply.py extra/ffmpeg6` 并断言锚点命中
   （`AV_CODEC_ID_BYTEVC2 = 0x21004`、isom_tags 的 `bv2C` fourcc）；
   下载并 md5 校验 `libbyteVC2dec.so`；configure 后断言
   `CONFIG_BYTEVC2_DECODER=1`；最终链接 `libijkffmpeg.so` 时显式
   `-lbyteVC2dec` 喂入，使其进入 `DT_NEEDED`（运行时缺库即加载失败，
   插件必须随包带上该 so）。
   armv7a / x86_64 不受影响（无 bv2C，与官方 ex_so 一致）。

`apply.py` 对 FFmpeg 树的修改（锚点插入）：拷入 4 个源文件；
`codec_id.h` 新增 `AV_CODEC_ID_BYTEVC2 = 0x21004`；`codec_desc.c` 表尾条目；
`allcodecs.c` extern；`libavcodec/Makefile` OBJS 条目；
`isom_tags.c` 增加 `bv2C` fourcc；`mov.c` 增加 bv2C extradata 读取与
parse table 注册。`bytevc2dec.c` 目标 FFmpeg ≥ 6.1（FFCodec/.p 风格），
与 n6.1.7 正好匹配。已在 CarGuo 钉版树实跑验证：11 处锚点全命中、重跑幂等。

注意：`init-android-ffmpeg6.sh` 要求 ffmpeg 树干净，打过补丁后重跑 init
会因工作树脏而拒绝——CI 每次全新 checkout 无此问题；本地重编先
`git -C extra/ffmpeg6 checkout .` 并删未跟踪的 bytevc2 源文件。

## 构建

CI：`.github/workflows/build-ijkffmpeg-bytevc2.yml`
（push 到 `dsplayer/bytevc2-ffmpeg6` 或手动 dispatch；dispatch 时发 Release，
tag 形如 `ijkffmpeg-bytevc2-ffmpeg6.1.7-YYYYMMDD`）。

本地（Linux x86_64）：

```sh
export ANDROID_NDK=/path/to/ndk/28.2.13676358
android/contrib/compile-ffmpeg6.sh arm64
# 产物：android/contrib/build/ffmpeg6-arm64/output/
#   libijkffmpeg.so libijkplayer.so libijksdl.so build-manifest.txt
```

## 产物与消费

- 三件套 `libijkffmpeg.so` / `libijkplayer.so` / `libijksdl.so` 必须同批
  提升，禁止与官方 ex_so 15.0.0 的 so 混装（lane 文档明示 do not mix）。
- `libijkffmpeg.so` 的 `DT_NEEDED` 含 `libbyteVC2dec.so`，插件 jniLibs
  arm64 必须同时带上它；arm32 继续用官方 ex_so 15.0.0 三件套。
- `build-manifest.txt` 记录 ffmpeg/openssl/ijk 源码 SHA 与产物 sha256。

## 回归清单（真机）

- B 站 bv2C 源软解起播、seek、倍速（SoundTouch 变速音质）
- 无后缀 HLS 源（FFmpeg 6 要求 mpegurl MIME，重点回归）
- RTSP 直播（含重定向）、HTTPS 源、硬解 crop 尺寸直播流
- 16K page 设备加载；无缝预载 prepareNext；内嵌字幕轨切换
