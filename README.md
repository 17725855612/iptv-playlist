# IPTV 直播源（联通网络实测可用）

- `iptv-all.m3u` — 131 条线路 / 77 频道（全部在联通网络实测通过）
- `iptv-best.m3u` — 精选：每频道最多 3 条

## 订阅地址（联通网络已验证）

- 版本锁定（立即生效）: https://fastly.jsdelivr.net/gh/17725855612/iptv-playlist@__SHA__/iptv-all.m3u
- raw: https://raw.githubusercontent.com/17725855612/iptv-playlist/main/iptv-all.m3u
- ghproxy: https://ghproxy.net/https://raw.githubusercontent.com/17725855612/iptv-playlist/main/iptv-all.m3u

## 分组

- 央视：CCTV-1 → CCTV-17（含 CCTV-5+）按数字排序；每条都用抽帧确认过台标/频道正确
- 卫视：32 个省级卫视（70 条线路）
- 4K：6 个频道
- 广东地方台：广州综合、广州新闻、广东珠江、广东少儿、揭阳综合
- 港澳台：7 条

已剔除：国际频道、广东省外地方台；以及本轮实测不通的线路。
