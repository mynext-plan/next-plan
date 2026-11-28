NEXT PLAN 网页 App 第一版
========================

文件说明
- index.html：完整应用界面和功能
- manifest.webmanifest：添加到主屏幕所需配置
- sw.js：静态资源离线缓存
- icon-192.png / icon-512.png：桌面图标

免费部署建议
1. 注册 GitHub 账号，创建一个 Public repository，例如 next-plan。
2. 上传本文件夹内的全部文件（注意 index.html 要在仓库根目录）。
3. 进入仓库 Settings -> Pages。
4. 在 Build and deployment 中选择 Deploy from a branch。
5. 选择 main 分支和 /(root)，保存。
6. 等待 GitHub Pages 发布，得到 https://用户名.github.io/next-plan/ 形式的网址。
7. 在 iPhone Safari 打开该网址，点分享按钮 -> 添加到主屏幕。

使用
- 在“首页”添加今日计划。
- 在“计划”选择日期查看当天任务。
- 在“目标”建立工作、健身、学习、生活目标。
- 在“我的”导出 JSON 备份或从 JSON 文件恢复。
- 建议每周导出一次备份到 iCloud Drive 或“文件”App。

重要限制
- 计划数据存储在当前 iPhone 浏览器本地 localStorage，不会自动同步到其他设备。
- 清除 Safari 网站数据、卸载/移除网页 App 或更换设备可能造成数据丢失；请定期导出备份。
- 此版提醒是前台定时提醒。浏览器页面关闭、iOS 暂停网页或设备重启后，网页无法保证准时触发。
- iOS Web Push 需要安装到主屏幕、HTTPS、用户授权以及额外的 Push 服务端；这版未实现远程推送。
- 如需可靠离线本地通知，建议未来改为原生 iOS App。
