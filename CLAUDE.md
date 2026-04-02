# g0v 大松知識庫

g0v 零時政府歷屆黑客松（大松）提案資料庫。涵蓋 2012 年至今共 70+ 屆大松，超過 1200 筆提案紀錄、651 位提案者。

## 資料結構

- `data/by-hackathon/` — 每屆大松一個 md 檔，包含所有提案（提案者、專案名、關鍵字、簡報連結、授權）
  - 檔名格式：`g0v-hackathXXn-YYYY-MM-DD.md`
- `data/presenter-index.md` — 依提案者索引，可查某人歷屆參與紀錄

## 使用方式

### 搜尋關鍵字
```bash
grep -ril "關鍵字" data/by-hackathon/
```

### 搜尋提案者
```bash
grep -A 3 "提案者.*某人" data/by-hackathon/*.md
# 或直接查提案者索引
grep -A 10 "## 某人" data/presenter-index.md
```

### 查特定屆
直接讀 `data/by-hackathon/g0v-hackathXXn-YYYY-MM-DD.md`

## 資料來源

- 原始資料：[g0v/g0v-database](https://github.com/g0v/g0v-database)
- 資料源頭：[ronnywang/ronny-github](https://github.com/ronnywang/ronny-github)

## 更新

```bash
cd /tmp && git clone --depth 1 https://github.com/g0v/g0v-database.git
# 然後重新跑轉換腳本
```
