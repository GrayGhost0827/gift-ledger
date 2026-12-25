# 人情簿 GiftLedger

> 随了多少、该回多少，一本账记清。

表姐家孩子满月，你翻了十分钟微信账单，才想起两年前自己结婚时她随了 1,200。回 1,000 怕少了，回 1,500 又怕突兀。人情簿把「谁给过我多少、我给过谁多少、下次该回多少」记在一本离线账里：婚礼、满月、乔迁、寿宴、升学、丧事都能记，随礼前看一眼，回礼不失礼。

![人情簿首页：年度人情账、近期提醒与待回礼](screenshots/01-home.png)

`Android 8.0+` · `离线可用` · `不申请任何权限` · `零第三方依赖` · `APK 约 95 KB` · `v1.0`

---

## 一眼看懂

### 原来有多麻烦

- **人情账散落在微信红包、纸质礼单和脑子里**：过了两年只记得「表姐随过」，具体是 800 还是 1,200 说不清，回礼只能靠猜。
- **回礼金额没有参照**：给多了自己肉疼，给少了怕失礼；问家里人，各地说法还不一样。
- **待回礼和生日容易忘**：别人先随了礼，自己一直没找到机会回；生日当天才想起来，礼物已经来不及准备。

### 它怎么解决

1. **记一笔** → 选亲友、选事件、填金额和日期，收礼/随礼分开记；首页按年汇总「今年随礼多少、收礼多少、净支出多少」。
2. **随礼前看回礼参考** → 按「对方最近给过我的金额（对等）+ 我同类事件随礼的中位数（行情）」算出建议额，并把理由一条条写出来，可一键采用。
3. **首页看提醒** → 7 天内的生日、还欠着人情的亲友、最近记录都摆在第一屏；点一下就能跳到详情或记一笔。

### 界面一览

| 画面 | 说明 |
| --- | --- |
| ![首页](screenshots/01-home.png) | 首页：年度随礼/收礼/净支出、待回礼人数、近期提醒、按月支出柱状图、事件类型分布、最近记录（最多 4 笔） |
| ![亲友](screenshots/02-contacts.png) | 亲友：8 位示例亲友、姓名搜索、关系筛选、收/送金额与「待回礼 / 已平 / 多送 / 暂无」状态 |
| ![亲友详情](screenshots/03-contact-sheet.png) | 表姐详情：收礼 ¥1,200、随礼 ¥800、差额 -¥400（待回礼），以及两笔往来时间线；底部可直接「给 TA 记一笔」 |
| ![记一笔](screenshots/04-add-sheet.png) | 记一笔：表姐婚礼的「回礼参考 ¥1,100」、E/M 两条理由、加权说明、待回礼提示与参考记录，可「采用」或「复制」 |
| ![记录](screenshots/05-records.png) | 记录：2026 年共 11 笔、年份/方向筛选、按月分组流水、筛选小结与随礼去向 |

### 30 秒上手

1. 安装 APK → 打开 → 空状态点「载入示例数据」先逛一圈（不会自动塞数据；也可以从空白开始）。
2. 在「亲友」里添加亲友（姓名必填，关系、生日、备注可选），或直接在首页点「＋ 记一笔」。
3. 记一笔时选「随礼」，回礼参考卡会自动出现；点「采用」填入建议金额，也可以自己改。保存后在首页和记录页都能看到。
4. 在「设置」里可导出 xlsx 表格、备份/恢复 JSON、切换大字模式、清空数据。

### 功能清单

- **首页**：年份切换、年度收/送/净支出、待回礼人数、7 天生日与待回礼提醒、按月随礼柱状图、事件类型分布、最近记录、复制年度小结。
- **亲友**：搜索与关系筛选、往来统计、按日期倒序的往来时间线、编辑/删除、给 TA 记一笔。
- **记录**：年份 + 方向筛选、按月分组、筛选汇总与类型分布、编辑/删除、复制筛选小结。
- **回礼参考**：E（对等）/ M（行情）/ 关系默认三条依据，2:1 加权，统一取整，理由链与待回礼提示；编辑已有记录时排除自身。
- **提醒**：7 天内生日（含今天、跨年、2 月 29 日）与待回礼 top3；纯 App 内提醒，不发通知。
- **数据与隐私**：数据只存本机、不联网、无账号、无任何权限；支持 Excel 导出与 JSON 备份/恢复。

### 下载安装

- 下载 [`releases/GiftLedger-v1.0.apk`](releases/GiftLedger-v1.0.apk)（94,692 字节，约 95 KB，Android 8.0+）。
- 发布签名：release 证书 `CN=GrayGhost Portfolio`（RSA 4096，SHA-256 `0805ae3e75bdb62452253a5537e5527425fed13a42b0b770a80ba95f996e863c`）；校验方式与证书详情见 [`docs/测试报告.md`](docs/测试报告.md)。
- 镜像：[AtomGit · GrayGhost/gift-ledger](https://atomgit.com/GrayGhost/gift-ledger)（GitHub 为主仓库，内容同步更新）。
- 文件管理器点开安装；首次需允许「安装未知应用」。新版本直接覆盖安装，数据保留；**卸载会清空本地数据**，请先在「设置 → 导出备份（JSON）」保存。
- 完整使用说明见 [`docs/使用说明.md`](docs/使用说明.md)。
- 本仓库是作品集项目：包含可安装 APK、真机截图与技术文档，**不包含完整源码**；关键实现以代码片段形式放在 [`docs/技术实现.md`](docs/技术实现.md)。

---

## 技术实现

> 这一层写给工程师和面试官：为什么这样做、数据怎么存、核心算法、怎么验证。

### 技术选型与约束

| 决策 | 选择 | 理由 |
| --- | --- | --- |
| 语言 / UI | 纯 Java（source/target 8）+ 原生 View，无 XML layout | 零依赖、包体小、行为可控；适配横屏平板与竖屏手机 |
| 依赖 | 零第三方库，APK 约 95 KB | 没有 SDK、广告、统计；离线可用 |
| 存储 | 本机 JSON（`files/giftledger.json`），原子写 + `.bak` 回退 | 无需数据库；单文件便于备份与整体校验 |
| 权限 | 不申请任何权限（无 INTERNET / 存储 / 通知） | 数据不出本机；导出走 SAF（系统文件选择器） |
| 构建 | aapt2 → javac → d8 → apksigner（脚本可复现） | 不依赖 Gradle，构建结果可核对 |
| 测试 | 纯 JVM 单测 34 个（`core` 包零 Android 依赖）+ 真机截图验证 | 算法与边界可重复验证；UI 用真机截图验收 |

### 架构

```
MainActivity（唯一 Activity：4 个 tab + 弹层；原生 View 代码拼装）
  ├─ Theme.java / Charts.java        暖红金色板、柱状图、事件分布条
  ├─ data/Store.java                 JSON 序列化、容错解析、备份、校验、示例种子
  ├─ core/GiftEngine.java            回礼建议、往来统计、待回礼、生日、年度汇总、筛选
  ├─ core/Export.java + GiftText     三表 xlsx 行构造、可复制文案
  └─ com.dsh.kit.*                   Ui / Sheet / JsonFile / Saf / Xlsx / Dates / Money
```

- `core/`：纯领域模型与算法（`Contact`、`Record`、`Suggestion`、`ContactStats`、`YearSummary` 等），不 import `android.*` 与 `org.json`，可直接在 JVM 上测。
- `data/`：`Store` 负责 `giftledger.json` 读写、坏数据丢弃计数、备份与恢复解析；界面只操作内存 `List`，每次写操作后调用 `save()`。
- `MainActivity`：4 个 tab 与「记一笔 / 亲友详情 / 添加亲友 / 选择亲友 / 关于」弹层；数据流 `UI → Store → GiftEngine 纯函数 → Suggestion / YearSummary → UI`，`GiftEngine` 不修改任何数据。

### 数据模型

`files/giftledger.json`（以 2026-12-24 的示例数据为例，节选表姐与两笔记录）：

```json
{
  "version": 1,
  "app": "gift-ledger",
  "contacts": [
    { "id": "c1", "name": "表姐", "relation": "亲戚", "birthday": "12-26",
      "note": "大姨家，住城东", "color": "#B3261E" }
  ],
  "records": [
    { "id": "r1", "contactId": "c1", "type": "wedding", "direction": "in",
      "amountCents": 120000, "date": "2024-06-07", "note": "我结婚时表姐随的",
      "createdAt": 1717722001000 },
    { "id": "r2", "contactId": "c1", "type": "baby", "direction": "out",
      "amountCents": 80000, "date": "2026-10-03", "note": "表姐二胎满月",
      "createdAt": 1790989202000 }
  ]
}
```

- 金额一律 `long` 分：`amountCents` 存整数分，界面用 `Money.yuan` 展示；加权与求和全程整数运算。
- `direction`：`in` = 收礼（对方给我），`out` = 随礼（我给对方）；`type` 固定 8 类；关系固定 6 类。
- `birthday` 只存 `MM-dd`；`createdAt` 用于同日多笔的稳定排序；`color` 为头像色。
- 读入时校验字段与类型，金额 ≤ 0、日期非法、亲友不存在的孤儿记录会被丢弃并计数；上限 2000 亲友 / 20000 记录。

### 核心算法

**回礼建议（E + M 的 2:1 加权）**

- `E`（对等）：该亲友 `direction=in` 的最近一笔，按日期倒序、同日 `createdAt` 倒序；没有则 0。
- `M`（行情）：我 `direction=out` 且 `type` 等于本次事件的全部记录，取金额中位数；样本 ≥ 2 才启用，否则 M = 0（包含给该亲友的同类随礼，但不含当前正在编辑的记录）。
- 分支与取整：

| 条件 | 建议额 | 算法说明行 |
| --- | --- | --- |
| E>0 且 M>0 | `roundGift((2E+M)/3)` | 按「2 份对等 + 1 份行情」加权后取整 |
| 仅 E>0 | `roundGift(E)` | 按对等金额取整 |
| 仅 M>0 | `roundGift(M)` | 按同类事件行情取整 |
| 都为 0 | 关系默认：亲戚 800 / 朋友 600 / 同事 400 / 同学 400 / 邻居 200 / 其他 300 | 还没有往来，按关系（xx）默认建议 |

- 取整口径 `roundGift`：结果 ≥ ¥100 时四舍五入到整百元，< ¥100 时四舍五入到整元；加权、仅 E、仅 M 三条计算分支都走它，关系默认值本身已是整百。
- 示例（截图数据）：表姐婚礼 E=1200（2024-06-07 收礼），婚礼随礼样本 600/800/1000/1200 → M=900；(2×1200+900)/3=1100 → 取整 1100。E=600、M=800 → 700；E=400、M=900 → 600；仅 E=1200 → 1200；仅 E=450 → 500。
- 解释链：`reasonLines` 依次给出 E 行、M 行、算法说明；`hint` 在对方给我合计更多时提示「TA 给你的合计比你还多 ¥400」；`references` 最多两条（E 的那笔 + M 样本里最近的一笔），供弹层展示「参考」。

**其它要点**

- 中位数：排序后奇数取中；偶数取中间两数平均，按分四舍五入（`(a+b+1)/2`，如 800/801 → 801）。
- 往来净额：`diff = given - received`；`<0` 待回礼、`=0` 有记录为已平、`>0` 我多送；待回礼列表按差额降序取前 3。
- 跨年生日：生日转成 2000 年的 `LocalDate`（闰年，2/29 合法），`nextBirthday` 先看今年、已过则看明年；平年 2/29 夹到 2/28；窗口 `0..7` 天，按天数升序。
- 年度汇总：`net = out - in`；`byMonthOut[12]` 只统计随礼；`byTypeOut/byTypeIn` 固定 8 个 key（含 0）；笔数含收礼与随礼。
- 筛选：年份为 null 表示全部；方向 null/空/`all` 表示全部；按日期倒序、同日 `createdAt` 倒序、再按 id 倒序保证确定性。
- 导出：三张 sheet（礼金明细 7 列 / 亲友往来 6 列 / 年度汇总 17 列），表头暖红、首行冻结、金额 `¥#,##0.00` 格式，手写 OOXML，零依赖。

### 工程细节

- **数据不丢**：`JsonFile.write` 先写 `.tmp` 并 `fsync`，再把旧主文件转成 `.bak`、原子替换；启动读主文件失败时自动回退 `.bak`。编辑记录保存失败会回滚旧值，不把坏状态留在界面。
- **备份与恢复**：备份 JSON 带 `exportedAt`；恢复前先完整解析校验，再二次确认「用备份替换当前数据」，并提示被忽略的无效条目数；空文件、非 JSON、无有效内容都有明确错误文案。
- **导出与文件访问**：xlsx 与 JSON 都经 SAF 让用户选保存位置，不需要存储权限；文件名带日期（`人情簿-导出-yyyy-MM-dd.xlsx` / `人情簿-备份-yyyy-MM-dd.json`）。
- **宽屏 / 窄屏**：以 760dp 为断点（`Ui.wide`），平板用两栏看板（首页 Hero+提醒 / 图表+最近记录；记录页流水 + 筛选小结），手机单列堆叠；`onConfigurationChanged` 重新布局。
- **大字模式**：`Ui.fontScale` 1.0 / 1.2 切换，`recreate()` 前把 tab 与筛选写入 `SharedPreferences`，重建后保留当前页。
- **错误处理**：输入校验（姓名、金额格式、金额 > 0、生日月日需成对且合法）、保存失败 toast、坏数据丢弃、演示入口异常不影响主界面。

### 测试

- JVM 单元测试 **34 个用例全部通过**（`34 passed, 0 failed`）：中位数、取整、回礼建议全部分支、编辑排除自身、往来统计、待回礼 top3、生日（跨年/2-29/边界）、年度汇总、筛选排序、演示数据、金额边界、xlsx 结构与行合计、可复制文案。详见 [`docs/测试报告.md`](docs/测试报告.md)。
- 构建验证：`com.dsh.giftledger`，versionCode 1 / versionName 1.0，minSdk 26 / targetSdk 34，APK 94,692 字节，v2/v3 签名通过，`aapt2 dump permissions` 无任何权限。
- XLSX 校验：测试写出 `build/test-export.xlsx`，`openpyxl` 打开为 3 个 sheet（15 / 9 / 4 行），冻结 `A2`，金额为数值。
- 真机验证：Yan's Pad（2880×1800）安装并运行，5 张截图即来自真机；首页、亲友、表姐详情、记一笔（回礼参考 ¥1,100）、记录页均正常渲染。

### 代码片段

> 完整源码未公开；以下片段与仓库源码一致。`app/src/com/dsh/giftledger/core/GiftEngine.java:229-243`（中位数，偶数样本按分四舍五入）：

```java
    public static long median(List<Long> values) {
        if (values == null || values.isEmpty()) return 0L;
        List<Long> v = new ArrayList<>();
        for (Long x : values) {
            if (x != null) v.add(x);
        }
        if (v.isEmpty()) return 0L;
        Collections.sort(v);
        int n = v.size();
        if (n % 2 == 1) return v.get(n / 2);
        long a = v.get(n / 2 - 1);
        long b = v.get(n / 2);
        // 非负金额：a + b 为奇数时向上取整到分（如 800、801 → 801）
        return (a + b + 1L) / 2L;
    }
```

完整的分支选择、理由链与取整实现见 [`docs/技术实现.md`](docs/技术实现.md)。

### 项目结构

```
portfolio/repos/gift-ledger/
  app/                              # 本地源码（不公开）
    src/com/dsh/giftledger/         # MainActivity、Charts、Theme
      core/                         # GiftEngine、Suggestion、ContactStats、YearSummary、BirthdayCode、Export、DemoData 等
      data/Store.java               # JSON 读写、备份、校验
    src/com/dsh/kit/...             # 共享工具箱（Ui / Sheet / JsonFile / Saf / Xlsx / Dates / Money）
  test/TestMain.java                # 34 个 JVM 用例（不公开）
  docs/                             # 使用说明 / 技术实现 / 开发日志 / 测试报告
  releases/GiftLedger-v1.0.apk           # 可安装包；screenshots/ 为 5 张真机截图
```

仓库公开白名单：`README.md`、`LICENSE`、`releases/`、`screenshots/`、`docs/`；`app/`、`test/`、`build/`、`app.properties`、`screenshot-plan.md` 留在本地。

### 演示 / 自动化入口

| extra | 作用 |
| --- | --- |
| `demo=true` | 数据为空时载入示例数据（8 位亲友、14 笔记录，日期相对今天生成）；已有数据时不覆盖 |
| `tab=0..3` | 直接打开首页 / 亲友 / 记录 / 设置 |
| `sheet=add` + `contact`、`dir`、`type` | 打开「记一笔」并预选亲友、方向、事件；如 `contact=c1&dir=out&type=wedding` |
| `sheet=contact` + `id` / `sheet=record` + `id` | 打开指定亲友详情 / 记录编辑；如 `id=c1`、`id=r2` |
| `sheet=contact-add` | 打开「添加亲友」 |

```sh
am start -n com.dsh.giftledger/.MainActivity \
  --ez demo true --ei tab 0 \
  --es sheet add --es contact c1 --es dir out --es type wedding
```

截图用的 extras 见 [`screenshot-plan.md`](screenshot-plan.md)（本地文件，不随仓库公开）。

### 已知限制与 Roadmap

- **不单独标记「已回礼」**：待回礼由往来余额推断；回礼后余额变化，状态会随之更新，但没有「这笔是回哪笔」的关联。
- **一条记录只关联一位亲友**：多人合送请拆成多条；没有礼物清单、请柬或照片。
- **生日只记月日、不含农历**；**没有通知**：生日提醒只在 App 内展示 7 天窗口，不发系统通知、不申请通知权限。
- **单机离线**：没有账号、云同步与多设备合并；换机靠 JSON 备份整份恢复，xlsx 只导出不导入。
- **建议仅供参考**：算法只使用本机已有往来与同类事件行情，不联网查「当地行情」；实际金额由用户决定。
- Roadmap：回礼关联与「已回礼」标记、农历生日、CSV/JSON 导入合并、多人合送与礼物清单。

### 开发日志

需求澄清、取整口径（B 方案 `roundGift`）的确认过程、真机验证与复盘见 [`docs/开发日志.md`](docs/开发日志.md)。

---

## 版本记录

| 版本 | 内容 |
| --- | --- |
| 1.0 | 首发：亲友与往来记录、回礼参考（E+M 加权与解释链）、待回礼、7 天生日提醒、年度汇总与图表、筛选、xlsx 导出、JSON 备份/恢复、大字模式、示例数据 |

## 常见问题

**回礼建议是怎么算的？** 先看对方最近一次给你的金额（E），再看你同类事件随礼的中位数（M）；两者都有时按 2 份 E + 1 份 M 加权，结果 ≥ ¥100 四舍五入到百元、< ¥100 到元；没有往来时按关系给默认值。弹层里会把依据逐条写出来。

**会偷偷上传我的亲友信息吗？** 不会。APK 不申请任何权限，没有 `INTERNET`，没有第三方 SDK 和账号；数据只在本机私有目录。

**数据存在哪？卸载会丢吗？** 存在本机 App 私有目录的 `giftledger.json`。卸载会清空；换机或重装前请在「设置 → 导出备份（JSON）」保存。

**导出 xlsx 能再导回 App 吗？** 不能。xlsx 用于 Excel/WPS 查看与打印；要恢复数据请用「恢复备份」导入 JSON。

**为什么我这里的建议金额和截图不一样？** 示例数据按安装当天生成，记录日期、生日和「今年」汇总都会随日期变化；建议金额取决于你本机真实的往来和同类随礼样本，截图只是 2026-12-24 的一组例子。

**支持哪些 Android 版本？** Android 8.0（API 26）及以上，平板横屏与手机竖屏都可用。

## 许可证

[MIT](LICENSE)
