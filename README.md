# QX-Scripts

## 📱 京东 & 京东外卖 去广告精简（Quantumult X 一键导入）

在手机 **Safari 浏览器**点击下方链接，即可打开一键导入页面自动配置到 Quantumult X：

👉 **[点此打开手机一键导入页面](https://raw.githack.com/chb1991/QX-Scripts/main/index.html)**

---

### 手动订阅地址（备用）

- **分流规则（Filter）**：
  `https://raw.githubusercontent.com/chb1991/QX-Scripts/main/JDPure.filter.list`
- **重写与 MitM（Rewrite）**：
  `https://raw.githubusercontent.com/chb1991/QX-Scripts/main/JDPure.rewrite.snippet`
- **重写与 MitM（jsDelivr CDN 免代理线路）**：
  `https://cdn.jsdelivr.net/gh/chb1991/QX-Scripts@main/JDPure.cdn.snippet`

### 使用提示
1. 确保 Quantumult X 已开启 **重写（Rewrite）** 与 **MitM**（且系统已安装并信任证书）。
2. 建议在 QX 配置文件 `[general]` 下添加 `udp_drop_list = 443` 屏蔽 QUIC。
3. 如需调整「保留特价 / 保留新品 / 我的页保留钱包」开关，直接在 **京东 App → 我的 → 右上角设置 → 去广告设置** 中点击切换即可。
