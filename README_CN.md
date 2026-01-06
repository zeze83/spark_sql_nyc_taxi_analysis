# NYC Yellow Taxi 出行数据分析（Spark SQL）

本项目使用 **Spark SQL** 对纽约市 Yellow Taxi 出行数据进行分析，
展示在 **千万级 Parquet 数据** 场景下，如何使用 SQL 完成可扩展的数据分析任务。

项目重点不在工程部署，而在于：
- 大数据语境下的 SQL 分析能力
- Spark SQL 的实际使用方式
- 窗口函数等高级 SQL 技巧

---

## 数据集说明

- 数据来源：NYC Taxi & Limousine Commission（TLC）
- 时间范围：2025 年 1 月 – 3 月
- 数据格式：Parquet
- 数据规模：千万级出行记录
- 数据粒度：单次出租车行程（Trip-level）

> 由于数据体量较大，原始 Parquet 文件未直接上传至仓库。
> 可从 NYC TLC 官方网站下载对应月份数据并在本地运行 Notebook。

---

## 技术栈

- Apache Spark 3.5.0
- Spark SQL / PySpark
- Python
- Parquet

---

## 分析内容概览

- 按日 / 月 / 小时维度统计出行量与收入指标
- 分析不同上车区域的收入贡献情况
- 使用 **窗口函数（RANK）** 对每日高收入区域进行排名分析
- 展示在大数据场景下 SQL 查询的正确组织方式
