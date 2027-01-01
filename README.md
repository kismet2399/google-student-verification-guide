# Google AI 学生优惠 · SheerID 验证操作指引

办理 Google One AI 学生优惠（日区）时的 SheerID 学生身份验证流程。按顺序做，别跳步。

---

## 开始前：确认节点和账号

1. **切到日本节点**（VPN）。
2. 打开 <https://one.google.com/ai-student>，确认能看到「大学生专属优惠」页面：

![大学生专属优惠页面](assets/student-offer.jpg)

> ⚠️ **看不到学生优惠 → 账号不行，或者节点不行。换节点 / 换账号再试。**

---

## 一、安装扩展程序

> 需要在电脑上使用 **Chrome**。

1. 下载扩展压缩包并解压：[`extension/Extension-Gemini.zip`](extension/Extension-Gemini.zip)
2. Chrome 地址栏输入 `chrome://extensions/`，打开右上角的**开发者模式**
3. 点击**加载已解压的扩展程序**，选择解压后的文件夹（`Extension Gemini`）

> 扩展只在 `one.google.com` 上运行，只读取 SheerID 链接保存在本地浏览器里，不会上传到任何地方。

---

## 二、获取 SheerID 链接

1. 安装完成后，打开 <https://one.google.com/ai-student>
2. 扩展会**自动捕获** SheerID 链接（扩展图标上出现 ✔ 角标）
3. 点扩展图标 → 点 **Copy URL** 复制链接
4. 把复制到的链接发给机器人

> ⚠️ **请不要自己打开链接，也不要填写任何信息**，其余由我们处理。

---

## ⚠️ 三、如果你之前打开过链接

该验证**将被拒绝**。请使用扩展重新获取**新生成**的链接，并且**绝对不要打开它**。

---

## 四、查看状态

- 验证完成后会通知你

---

## 常见问题

| 现象 | 处理办法 |
| --- | --- |
| 打开 ai-student 看不到学生优惠 | 账号不行或节点不行，换日本节点 / 换账号再试 |
| 扩展弹窗一直显示 Waiting for page data | 在 ai-student 页面刷新一次（F5），让扩展重新捕获 |
| 扩展图标没有 ✔ 角标 | 确认当前页是 `one.google.com/ai-student`，并且扩展已启用 |
| 之前手快打开过链接 | 见第三节，重新获取新链接，千万别再打开 |
