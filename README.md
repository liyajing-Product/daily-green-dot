# 🌱 Daily Green Dot

每天点亮 GitHub 贡献图上的一个小绿点。

每天北京时间中午，GitHub Actions 会自动在 [daily-log.md](daily-log.md) 里写下当天的一条打卡记录并提交。一天一点，慢慢攒成一片小森林。

[![Daily green dot](https://github.com/liyajing-Product/daily-green-dot/actions/workflows/daily-checkin.yml/badge.svg)](https://github.com/liyajing-Product/daily-green-dot/actions/workflows/daily-checkin.yml)

## 怎么运转

- `.github/workflows/daily-checkin.yml` 在每天北京时间 12:23 自动运行，18:23 和 22:23 再兜底检查。
- 当天已有记录就跳过，所以同一天只会产生一次打卡提交。
- 记录写在 [daily-log.md](daily-log.md)，提交作者是仓库所有者。
