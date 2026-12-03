# 达芬奇 OFX
 
适用于 Windows x64 版 DaVinci Resolve 的自制 OpenFX 插件。此仓库只发布插件安装包，不包含第三方商业插件、工程素材或源码。

| 插件 | 下载 |
| --- | --- |
| Auto Look Match V0.6.5 固定参考帧版（试用） | [Windows x64 / CUDA](AutoLookMatchControlled-v0.6.5-FixedFrame-Windows-x64-CUDA.zip) |
| AutoLookMatch Unified | [Windows x64](AutoLookMatchUnified-Windows-x64.zip) |
| SkinLab SSS | [Windows x64](SkinLabSSS-Windows-x64.zip) |
| SkinLab SSS Plus | [Windows x64](SkinLabSSSPlus-Windows-x64.zip) |
| 年年·肤光 SkinLight 1.2（经典双层） | [Windows x64 ZIP](SkinLight-v1.2-Windows-x64.zip) · [双击安装器](https://github.com/killenzhou/DaVinci-OFX/releases/download/skinlight-v1.2/SkinLight-Setup.exe) |

退出 Resolve，解压所需 ZIP，把其中的 `.ofx.bundle` 目录复制到 `C:/Program Files/Common Files/OFX/Plugins/`，再启动 Resolve。若已安装同名插件，先备份原目录。包内附许可证；下载校验见 [SHA256SUMS.txt](SHA256SUMS.txt)。

## Auto Look Match V0.6.5 固定参考帧修订

- 新建节点默认固定参考帧；参考帧为OFX时间0，超出片段范围按边界限制。旧节点保存的分析方式不自动改变。
- 同名bundle会替换旧V0.6.5，其他插件包保持不变。请先备份旧bundle及工程；安装与回退详见ZIP内说明。
- 默认保留V5/V6.1观感，四个柔和上限置顶，肤色参考匹配和试验灰片增强默认关闭。
- 本地核心/GPU与真实DLL模拟宿主检查通过；Resolve真实播放、工程重开和用户场景闪烁仍待验收，不承诺完全消除闪烁。

仓库仅提供精简的可安装bundle、许可证和说明；不上传开发测试素材、截图、本机验证日志或源码。
## SkinLight 1.2 经典双层

默认复现原版 SSS → Plus 的处理顺序，保留两层各前两项控制；原版 SSS 和 Plus 包保持原样。下载 ZIP 后退出 Resolve，双击其中的 `SkinLight-Setup.exe`。此包会更新已有同 ID 的 SkinLight；恢复功能见包内说明。

已完成 C++ / Windows x64 编译、RTX 3090 独立测试、108 组一致性检查及隔离升级/回滚。独立测试约 2.9 倍速度差包含模拟宿主和复制开销，非 Resolve 播放提速保证。Resolve 真实镜头、长期播放与导出尚未验证。详见 [发布说明](https://github.com/killenzhou/DaVinci-OFX/releases/tag/skinlight-v1.2) 及 ZIP 内 `TEST-RESULTS.md`。
