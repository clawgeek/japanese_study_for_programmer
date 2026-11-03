# 程序员对日 IT 日语术语表（双语）

> 面向在对日 IT 项目里「看懂式样书、写日报、开会、读代码」的程序员。
> 每条含：**日本語 / 读音（罗马字） / 中文 / 场景备注**。
> 读音按日语 IT 现场常用读法标注；カタカナ 外来语 保留原写法。

---

## 1. 开发流程・工程（開発プロセス）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| 要件定義 | youken teigi | 需求定义 | 最上游，确定「做什么」 |
| 基本設計 | kihon sekkei | 基本设计 | 概要设计，系统整体结构 |
| 詳細設計 | shousai sekkei | 详细设计 | 模块/函数级设计（式样书主体） |
| 製造 / 実装 | seizou / jissou | 编码 / 实现 | 写代码阶段 |
| 単体テスト | tantai tesuto | 单元测试 | UT，函数/类级别 |
| 結合テスト | ketsugou tesuto | 集成测试 | IT，模块间联调 |
| 総合テスト | sougou tesuto | 系统测试 | ST，全系统验证 |
| ユーザテスト / UAT | yuuzaa tesuto | 用户验收测试 | 客户侧确认 |
| 保守 | hoshu | 维护 | 上线后运维 |
| 納品 | nouhin | 交付 / 交货 | 提交成果物给客户 |
| マイルストーン | mairusutoun | 里程碑 | 进度关键节点 |

## 2. 设计・式样书（設計・仕様書）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| 仕様書 | shiyousho | 式样书 / 规格书 | 对日项目最核心文档 |
| 設計書 | sekkeisho | 设计书 | 基本/详细设计文档 |
| テスト仕様書 | tesuto shiyousho | 测试式样书 | 定义测试用例 |
| 操作手順書 | sousa tejunsho | 操作手册 | 运维/用户操作说明 |
| 画面設計 | gamen sekkei | 界面设计 | UI 布局与项目定义 |
| 帳票設計 | chouhyou sekkei | 报表设计 | 打印/输出格式 |
| ER図 | ER zu | 实体关系图 | 数据库结构图 |
| フロー図 | furoo zu | 流程图 | 处理逻辑流程 |
| 項目定義 | koumoku teigi | 字段/项目定义 | 每个输入项的含义与格式 |
| 画面項目 | gamen koumoku | 画面字段 | 界面上的输入/显示项 |
| 機能 | kinou | 功能 | 一个业务功能点 |
| 改修 | kaishuu | 改造 / 修改 | 需求变更后的代码改动 |
| 仕様変更 | shiyou henkou | 规格变更 | 需求变更 |

## 3. 测试（テスト）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| バグ / 不具合 | bagu / fuguai | Bug / 缺陷 | 现场最常用「不具合」 |
| デグレ | degure | 回归缺陷 | 改 A 坏 B（degeneration） |
| 再現 | saigen | 复现 | 让 bug 再次出现 |
| 確認 | kakunin | 确认 | 最常见动词之一 |
| 検証 | kenshou | 验证 | 验证修复/假设 |
| 正常系 | seijoukei | 正常路径 | 正向测试用例 |
| 異常系 | ijoukei | 异常路径 | 异常/边界用例 |
| エビデンス | ebidensu | 证据 / 截图 | 测试结果的留存证明 |
| 障害 | shougai | 故障 | 线上事故 |

## 4. 环境（環境）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| 開発環境 | kaihatsu kankyou | 开发环境 | Dev |
| テスト環境 | tesuto kankyou | 测试环境 | Test/STG |
| 本番環境 | honban kankyou | 生产环境 | 线上，严禁随意操作 |
| ローカル | rookaru | 本地 | 自己机器 |
| サーバ | saabaa | 服务器 | Server |
| デプロイ | depuroi | 部署 | 发布到环境 |
| リリース | ririisu | 发布 | 上线 |

## 5. 会议・商务沟通（会議・コミュニケーション）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| 朝会 | asakai | 晨会 | 每日站会 |
| 定例 | teirei | 例会 | 周期性会议 |
| 打ち合わせ | uchiawase | 碰头会 / 商讨 | 最常用「开会」说法 |
| 進捗 | shinchoku | 进度 | 汇报用 |
| 課題 | kadai | 课题 / 待解决问题 | 风险项也常说課題 |
| リスク | risuku | 风险 | Risk |
| 報告・連絡・相談（ほうれんそう） | hourensou | 报联商 | 日本职场基本功 |
| 申し送り | moushiokuri | 工作交接 | Handover |
| 合意 | goui | 达成一致 | 确认结论 |
| 承認 | shounin | 审批 / 批准 | 上级签字 |

## 6. 代码・编程（コード・プログラミング）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| メソッド | mesoddo | 方法 / Method | |
| クラス | kurasu | 类 / Class | |
| インスタンス | insutansu | 实例 / Instance | |
| 関数 | kansuu | 函数 / Function | |
| 変数 | hensuu | 变量 / Variable | |
| 配列 | hairetsu | 数组 / Array | |
| 例外 | reigai | 异常 / Exception | |
| デバッグ | debaggu | 调试 | |
| リファクタリング | rifakutaringu | 重构 | |
| コミット | komitto | 提交（Git） | |
| ブランチ | buranchi | 分支 | |
| プルリクエスト / PR | pururikuesuto | 合并请求 | |
| マージ | maaji | 合并 | |
| ソースコード | sousu koodo | 源代码 | |
| コメント | komento | 注释 | |
| ライブラリ | raiburari | 库 | |
| フレームワーク | fureemuwaaku | 框架 | |

## 7. 数据库（データベース）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| テーブル | teeburu | 表 | Table |
| カラム / 列 | karamu / retsu | 列 / 字段 | Column |
| 行 | gyuu | 行 / 记录 | Row |
| 主キー | shu kii | 主键 | Primary key |
| 外部キー | gaibu kii | 外键 | Foreign key |
| インデックス | indekkusu | 索引 | |
| トランザクション | toranzakushon | 事务 | |
| ストアド | sutoado | 存储过程 | Stored procedure |
| SQL | SQL | SQL | |

## 8. 邮件・敬语（メール・敬語）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| お疲れ様です | otsukaresama desu | 辛苦了 | 邮件/对话开头万能 |
| お世話になります | osewa ni narimasu | 承蒙关照 | 初次邮件开头 |
| ご確認ください | gokakunin kudasai | 请确认 | 发文件/结果后 |
| ご指摘 | goshiteki | 指出 / 指正 | 请提意见时用 |
| 修正 | shuusei | 修改 / 修正 | Fix |
| 対応 | taiou | 处理 / 对应 | 对应这个 bug |
| 依頼 | irai | 委托 / 请求 | 拜托对方 |
| 遅れ | okure | 延迟 / 落后 | 进度延误 |
| 見込み | mikomi | 预估 / 预期 | 完成見込み |
| 恐れ入ります | osoreirimasu | 不好意思 / 承蒙 | 客气致谢 |

## 9. 日报・进度（日報・進捗）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| 日報 | nihou | 日报 | 每天提交 |
| 作業内容 | sagyou naiyou | 工作内容 | 日报主体 |
| 予定 | yotei | 计划 / 预定 | 明日予定 |
| 完了 | kanryou | 完成 | |
| 未完了 | mikanryou | 未完成 | |
| 保留 | horyuu | 搁置 / 挂起 | On hold |
| 優先度 | yusendo | 优先级 | Priority |
| 見積もり | mitsumori | 估算 / 报价 | 工时/费用估算 |

## 10. 高频动词・短语（よく使う動詞）

| 日本語 | 读音 | 中文 | 场景备注 |
| --- | --- | --- | --- |
| 確認する | kakunin suru | 确认 | 全场最高频 |
| 修正する | shuusei suru | 修改 | |
| 対応する | taiou suru | 处理 | |
| 発生する | hassei suru | 发生 | bug 発生 |
| 再現する | saigen suru | 复现 | |
| ご確認お願いします | gokakunin onegai shimasu | 请确认（礼貌） | 邮件结尾 |
| 了解しました | ryoukai shimashita | 明白了 | 收到指令 |
| 失礼します | shitsurei shimasu | 告辞了 | 会议/通话结束 |

---

### 使用建议
- **看式样书**：先锁定第 2 类「设计・式样书」词汇，配合仓库 [`式样书/`](https://github.com/ChinaOpenClaw/japanese_study_for_programmer/tree/master/式样书) 里的带翻译样本对照看。
- **写日报**：套用第 9 类，固定「作業内容 / 予定 / 課題」三段式。
- **开会**：第 5 类 + 第 10 类的「了解しました / 失礼します」是保底生存句。
- 外来语（カタカナ）大多来自英语，看到不认识的先按英语读音猜，再回本表核对。
