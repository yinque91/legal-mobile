# 法条 · 手机离线法律助手

一个可以 **Add to Home Screen** 的离线 PWA。  
法律模型和法律资料都留在手机本地，不上传服务器。

> 这不是正式法律意见。重大事项请咨询执业律师或当地法律援助机构。

## 现在能做什么

- 手机浏览器里导入 `LegalOne-R1-1.7B` GGUF
- 断网后继续对话
- 导入自己整理的法条/司法解释 `.txt/.md`
- 本地关键词检索，把最相关的资料放进上下文
- 回答结构：争点 → 本地资料 → 分析 → 证据清单 → 下一步
- 没有资料时明确说“不足”，不假装引用法条

## 安装

1. 手机 Chrome / Edge 打开：
   - 开发地址：`http://电脑IP:8137/`
   - 或部署后的 GitHub Pages 地址
2. 浏览器菜单选择 **添加到主屏幕 / 安装应用**
3. 第一次必须联网打开一次，让 Service Worker 缓存界面
4. 从主屏幕打开已安装应用
5. 点右上角齿轮，导入 GGUF 模型
6. 模型导入后，开飞行模式测试；能回答即离线成功

## 模型

推荐：

```text
LegalOne-R1-1.7B GGUF
Q4_K_M
约 1.1–1.3 GB
```

下载页：

- 直接下载：https://github.com/yinque91/legal-mobile/releases/download/legalone-1.7b/LegalOne-1.7B.Q4_K_M.gguf
- 来源：https://huggingface.co/mradermacher/LegalOne-1.7B-GGUF

把 `.gguf` 文件传到手机（数据线、网盘、AirDrop 均可），在应用里选择导入。  
模型会存进浏览器 OPFS，不会每次重新导入。

不建议在手机导入 4B/8B；内存和发热会明显变差。

## 本地法律资料

在“设置 → 本地法律资料”导入 `.txt` / `.md`：

```text
民法典合同编（自己整理的条文）
劳动争议常用法规
当地法律援助指南
自己的办案笔记
```

用**空行**分段，每一段会成为一张检索卡。  
资料只在手机本地，不会上传。

默认内置的是“分析框架卡”，不是法条原文；正式引用必须自己核对现行法律。

## 开发

```bash
npm install
npm run dev
npm run build
```

`dist/` 是纯静态文件，可部署到 GitHub Pages、Cloudflare Pages 或任意静态服务器。

## 技术

- React + Vite
- wllama（llama.cpp WASM）
- OPFS 存储本地 GGUF
- Service Worker 缓存 app shell
- 单线程推理，优先兼容手机
- 本地 bigram 检索，无嵌入模型、无网络

## 限制

- iOS Safari 对 WebAssembly 内存限制更严格，1.7B 也可能被杀；Android 旗舰更稳。
- 首次加载模型需要几十秒到几分钟。
- 手机 CPU 推理速度取决于机型；长回答会发热降频。
- 法条更新、案号、时效计算必须人工核验。
- 不能替代律师，不能承诺胜诉，不能用于伪造证据。
