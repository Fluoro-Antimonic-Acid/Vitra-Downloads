# SnapUltra

从 4.0.0-rc4 起，Vitra 更名为 SnapUltra。原有用户可直接覆盖升级，无需卸载。为兼容旧版应用内更新，安装包沿用 Vitra 文件名。

为 Android 打造的相机监看、传图和照片工作室。首批适配 Nikon Z 30 和 NIKKOR Z DX 16–50mm f/3.5–6.3 VR。

## 安装和更新

在 [Releases](https://github.com/Fluoro-Antimonic-Acid/Vitra-Downloads/releases) 选择版本，下载 APK 后在 Android 12 或更新的系统上安装。首次安装及后续更新都由 Android 请求确认。请保留原应用及数据，安装失败时不要先卸载。

在「档案 → 右上角设置 → 版本与资源更新」可以手动查找新版、开启或关闭定期检查、选择接收候选版及仅在 Wi-Fi 下自动下载安装包。通知时间受系统和网络影响，连接相机热点时建议先结束拍摄、恢复上网连接。更新服务无需账号，检查时会向 GitHub 请求版本和镜头数据，不会上传照片、草稿或相机序列号。

## 镜头资源

套机镜头已内置。扩展包 v1 加入 [NIKKOR Z DX 24mm f/1.7](https://imaging.nikon.com/imaging/lineup/lens/z-mount/z_dx_24mmf17/) 与 [NIKKOR Z 40mm f/2](https://imaging.nikon.com/imaging/lineup/lens/z-mount/z_40mmf2/) 的尺寸与镜筒标识。镜头外观是按公开规格绘制的近似模型。扩展包只包含文字和数值，不改变相机固件、镜头或照片。

- `channel.json` 是由发行证书签名的版本及资源清单。
- `optics-1.json` 是首版镜头数据。
- 安装包的 SHA-256 校验值和第三方组件的许可、重建材料随各版本提供。

发行证书 SHA-256 为 `CAA9F25BE8FEEE4E7ADD6B9DE91C2FF1ACE6A5BCA4428C7A81BB9C0D70B577AF`。

本仓库用于 Vitra 的二进制发行。Vitra 自有代码保留所有权利，第三方组件按各自许可提供。Nikon 和 NIKKOR 为各自权利人的商标，Vitra 为独立应用。
