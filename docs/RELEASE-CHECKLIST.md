# MiZuKi 2.0.0 发布前检查清单

- [ ] 在全新的 Windows Edge 配置中，从最终 ZIP 解压安装，确认能打开直播间和常用功能。
  - 待记录最终签名包在全新 Windows Edge 配置中的首次安装结果。
- [ ] 在已安装的测试配置中验证发布者签名、原地更新、程序备份和回退。记录实机结果，不把离线回归写成已通过 Windows Edge 测试。
  - 生产更新中心已离线验证 RC2（1.8.5.3）到 2.0.0 的签名和包体；Windows Edge 的原地写入、备份和回退仍待记录。
- [ ] 核对隐私说明、扩展权限、第三方署名与许可，确认公开截图未带入无关账号或私人数据。
  - 已复核 2.0.0 的权限、隐私说明和项目声明；小博兔图形与一项上游代码的再分发授权仍未确认。README 表情栏截图已换为 2.0.0；`docs/live-controls.png` 仍显示旧版 Alt 提示。
- [x] 确认安装说明先讲首次安装，再讲未来更新；检查 README 链接与 Issue 入口。
- [x] 发布者在本机签名，已核对扩展版本、签名及包体。
  - `MiZuKi.zip` 的 SHA-256：`fa33195a7af4708ee13472b8f8fb56e23ea04cf0b80b662b9dd5b67dfecae1b8`
- [ ] 确认 [v2.0.0 Release](https://github.com/Quercus-L/MiZuKi/releases/tag/v2.0.0) 只附最终签名 ZIP，不上传私钥、口令、本机备份、待签载荷或签名工具。
- [ ] [下载入口](https://github.com/Quercus-L/MiZuKi/releases/download/v2.0.0/MiZuKi.zip) 可用后，再核对从下载到安装的完整流程。
