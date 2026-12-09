# Site Info 同步说明（通用版）

给你的 AI 代理（和你自己）看。要求 **Site Info App build 80 及以上**；一个地址下面分几件事（事件，第 4.1 节的 v2 格式）要 **build 83 及以上**。

## 1. 这是什么

Site Info 是一个 iPhone App（现场量房 + 项目跟进）。它能和你自己的一个**私有 GitHub 仓库**同步文字数据。仓库里三方各写各的文件夹，谁也不覆盖谁：

- **手机 App** 只写 `phone/`：项目、跟进卡、采购清单、同步状态、封面。
- **电脑上的 AI** 只写 `computer/`：整理好的项目跟进、整理好的采购清单（整份覆盖，靠 `version` 判断新旧）。
- **AI 代理** 派新单、改卡、传照片清单，只写 `inbox/`（只加新文件，不改、不删）。

照片、扫描、收据图片不进 GitHub，留在 iCloud 备份文件夹里。

**层级（build 83 起）**：项目（**一个地址**）→ 事件（job，一件事）→ 卡（item）→ vendor。手机上显示 **#6.2** = 项目 #6 的第 2 件事。

- **跟着事件走**：池子、下一步（`nextStep`）、Issue、工单号（`wo`）。
- **留在项目上**：项目名、地址、门店名、现场联系人、新店 / 老店、项目备注、相册。
- 同一个地址又来一件新事，是在原项目下**加一件事**，不是新建项目。

## 2. 准备

**给人做的（一次性）**

1. 在 GitHub 新建一个**私有仓库**，建的时候勾 **Add a README**（这样才有 `main` 分支和第一次提交；App 固定用 `main`）。
2. 做一把 **fine-grained token**：Repository access 只选这个仓库，Permissions 里 Contents 设成 Read and write。
3. 手机上先在 App 里设好 **iCloud 备份文件夹**。没设的话 App 不收 `inbox/`、不推 `phone/`、不合并 `computer/`（刚重装 / 换手机、还没从备份恢复时同理）。
4. 在 App 的项目跟进页底部点「设置 GitHub 同步」（设好以后在底部小条 → 设置 → GitHub 同步），填：
   - 「仓库（用户名/仓库名）」：写 `<你的用户名>/<你的仓库>`；`https://github.com/<你的用户名>/<你的仓库>` 这种写法也认。
   - 钥匙：上面那把 token。只存在这台手机的钥匙串里。

**给代理的**

- 代理要有这个仓库的读写权限，**自己另做一把 token（同样只选这个仓库、Contents 读写），或者用 deploy key（勾 write access）**。不要用手机上那把。
- 只往 `main` 分支推；一次提交推一个文件就行。
- 代理工作前先把本文读完，规则变了（本文更新了）也要重读。

**同步时机**：手机开着 App 时，打开、回到 App、下拉刷新、之后每 2 分钟收一次 `inbox/` 和 `computer/`；手机改完停一会儿、离开 App 时把变了的文件推到 `phone/`。手机没开 App 时，你推的东西在仓库里排着，下次打开按顺序收。

## 3. 仓库里的文件夹

| 路径 | 谁写 | 放什么 | 谁能删 |
|---|---|---|---|
| `phone/` | **只有 App** | 手机数据：`projects.json`、`followups/<项目 id>.json`、`purchases/<项目 id>.json`、`followups-sync.json`、`purchases-sync.json`、`inbox-sync.json`、`edits.json`、`covers.json`、`covers/<项目 id>.jpg`、`README.md` | 只有 App（项目删了封面也删）。别人别动，App 下次推会盖掉 |
| `computer/` | 电脑上的 AI | `项目跟进（电脑整理）.json`、`采购清单（电脑整理）.json`（文件名就是这两个，照写） | 不删，直接覆盖原文件，`version` 每次更新 |
| `inbox/` | AI 代理 | 派新单：`inbox/<文件名>.json`（只认 `inbox/` 这一层的 `.json`，子文件夹里的不算派单） | 推了不改、不删 |
| `inbox/photos/` | AI 代理 | 照片清单（照片本身在 iCloud，见 4.2） | 同上 |
| `inbox/edits/` | AI 代理 / 电脑 | 改已有的卡、换池子、改项目备注（见 4.3） | 同上 |

- App 按**文件名**记收过哪些（记在 `phone/inbox-sync.json` 的 `seen` 里），收过的不再读。所以推了的文件别改名、别改内容、别删（删了不影响已收的，但留着是记录）。
- 别删 `phone/inbox-sync.json`：换手机、重装以后 App 靠它找回收过哪些，免得同一单收两遍。
- 格式写坏、读不出来的文件，App 记一笔「读不出来」就当收过，不会再读。要补，推一个**新文件名**的。

## 4. 各种文件的格式

通用约定：

- 「文字」的字段，写成数字的（金额、电话）多数也认，App 会转成文字；下面标「只认文字」的除外。
- 空字符串、全是空白的文字当没写。
- 时间（`at`、`version`、`seen` 的值）写 ISO 8601，例如 `2026-11-07T15:02:11Z`；带不带小数秒都行；不带时区的按手机所在地；只写日期 `2026-11-07` 也读得出。
- 日期（`due`）只写 `yyyy-MM-dd`，当地日期。
- 文件用 UTF-8，不要 BOM。

### 4.1 派新单：`inbox/<yyyyMMdd>-<HHmmss>-<代理名>-<短名>.json`

例：`inbox/20261105-153000-myagent-springfield-door.json`。**一单一个文件。**

两种格式都收：

- **v2（推荐，build 83 起）**：最上面写 `"schema": 2`，项目里用 `jobs` 包卡，一件事一个元素。
- **v1（旧格式）**：没有 `schema`，卡直接写在项目的 `items` 里。App 怎么把它分到事件里见本节最后。

顶层：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `schema` | 整数 | v2 必填 | 写 `2`；不写当 v1 |
| `projects` | 数组 | 必填，不能是空数组 | 这一单涉及的项目 |
| `from` | 文字 | 否 | 你是谁（写进卡的进展里：「<from>派的单（收件箱）」；没写显示「AI 代理」） |
| `raw` | 文字 | 否 | 用户原话，留底用；App 不读，写不写都行 |

**项目**（`projects[]`）：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `name` | 文字 | 新项目建议写 | 项目名，短。新建时用它；没写用 `address`；都没有叫「收件箱的项目」 |
| `address` | 文字 | 新项目建议写 | 工地准确门牌地址（门牌号 + 街名 + 城市 + 州缩写 + 邮编，有 Suite / Unit **一定写准**）。App 用它认项目（见下面「认项目」）、找街景缩略图、判断时区 |
| `number` | 整数（"#6" 这种文字也认） | 否 | 手机上的项目编号 #6 的 6。**已有项目最好直接写它** |
| `id` | 文字（UUID） | 否 | App 的项目编号（见 `phone/projects.json`），知道就写 |
| `jobs` | 数组 | v2 用 | 这个项目里的事（见下表） |
| `items` | 数组 | v1 必填（可为空数组） | v1 要加的卡。v2 不写，卡写进 `jobs[].items` |
| `siteContact` | 文字 | 否 | 现场联系人名字 |
| `sitePhone` | 文字 | 否 | 现场联系人电话，原样写，只写一个号码，分机写 `ext. 3` |
| `storeName` | 文字 | 否 | 门店名（一行，不带地址） |
| `newStore` | 布尔 | 否 | `true` 新店（还没开张，可能还是工地）/ `false` 老店（开着的店）；看不出来别写 |
| `pool`、`issue` | 文字 | 否 | **v1 写法**（v2 写在事件上）。怎么收见本节最后的表 |

- `siteContact`、`sitePhone`、`storeName`、`newStore` **只补空栏**：手机上已经有值的不动（名字和电话各自判断）。要改已有的值，走 4.3。

**事件**（`jobs[]`，v2）：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `job` | 整数或文字 | 否 | **不写 = 新建一件事**；写序号（#6.2 的 `2`）或事件 id（`J1`、`WJ1`…，见 `phone/followups/`）= 往已有的那件事里加卡、补信息 |
| `title` | 文字 | 新建时建议写 | 这件事叫什么，短；没写用第一张卡的标题 |
| `wo` | 文字 | 否 | 工单号（work order），没有不写 |
| `issue` | 文字 | 否 | 现场有什么问题（两三句：哪里坏了、什么现象、多急；不写要做什么） |
| `nextStep` | 文字 | 否 | 下一步，一句话 |
| `pool` | 文字 | 否 | 换池子：`Request` / `Scheduled` / `Quoting` / `WIP` / `Done`（大小写、空格不管；内部名 `findVendor` / `scheduled` / `waiting` / `wip` / `done` 也认；旧名 `Waiting` 同 `Quoting`）。不写就不动。写了不认识的当没写 |
| `items` | 数组 | 否 | 要加的卡（字段见下）。可为空数组（只换池子 / 只补信息） |

- 写了 `job` 的：`issue`、`wo`、`nextStep` **只补空栏**（那件事已有的不动，要改走 4.3），`pool` 照写的换。
- `job` 认不出（序号写错、手机上删了）：记进 `phone/edits.json` 的 `invalid`，那几张卡照样收进项目的「未分单」，不丢。

**认项目**（v1、v2 一样）：

- 顺序：`id` → `number` → `address` → `name`（名字比较时不分大小写、只看字母和数字）。
- 地址：比「门牌 + 街 + Suite + 邮编前 5 位」；大小写、标点，`Street`/`St`、`Avenue`/`Ave`、`Highway`/`Hwy`、`North`/`N`，`Suite`/`Ste`/`Unit`/`#` 这些写法都当一样。**地址对上已有项目，就在它下面加事件 / 卡，不新建项目。**
- 同一个商场不同 Suite 是两个项目。一边有 Suite 一边没有、一边没写邮编这种拿不准的，App **新建项目**，收件箱结果里提一句「可能和 #N 同一地址」。所以 Suite、邮编要写准，已有项目最好直接写 `number`。
- 认不出时：有卡（或有带 `title` 的新事件）就新建项目；只换池子 / 只补信息的不新建；v2 里每件事都只带 `job` 的不新建，记「认不出项目」。

**卡**（`items[]`）：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `title` | 文字 | **必填**（没有就丢这一张卡） | 要做什么，短（建议 30 字以内） |
| `kind` | 文字 | 否 | `quote` 问报价 / `pay` 付给别人 / `collect` 别人付给我 / `todo` 其他。要小写；没写或不认识时按标题猜（猜不出当 `todo`） |
| `who` | 文字 | 否 | 对谁（vendor、客户的名字或公司） |
| `phone` | 文字 | 否 | 电话，只写一个号码，分机写 `ext. 204` |
| `email` | 文字 | 否 | 邮箱 |
| `amount` | 文字或数字 | 否 | 金额，只写数字不带 $；对方给范围的照原样（`850-900`） |
| `due` | 文字 | 否 | 跟进日期 `yyyy-MM-dd`，这天早上手机提醒；写不对的当没写 |
| `note` | 文字 | 否 | 背景（报修内容、注意事项） |
| `sms` | 文字 | 否 | 短信稿，要发给对方的原文；只去掉首尾空白，中间换行照留 |
| `market` | 文字 | 否 | 市场价参考，一两句 |
| `rush` | 布尔 | 否 | `true` = 加急（卡变粉红、排最上面）；不急别写 |
| `vendors` | 数组 | 否 | 问报价那张卡要比的几家 vendor |

- **电话稿 `brief` 不用再写**：写了照收，手机不显示。
- App 自己给卡编号 `H1`、`H2`…（项目里不重复），所以**不用写卡的 `id`**。

**vendor**（`vendors[]`）：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `name` | 文字 | **必填**（没有就丢这一家） | 名字 |
| `phone` | 文字 | 建议 | 电话，一个号码 |
| `email` | 文字 | 否 | 邮箱（见第 5 节：只抄公开写着的，不要猜） |
| `contact` | 文字 | 否 | 联系人 |
| `website` | 文字 | 否 | 官网 |
| `address` | 文字 | 否 | 这家店的地址 |
| `rating` | 数字 | 否 | 星级，如 `4.7`（数字文字也认） |
| `reviews` | 整数 | 否 | 评价条数 |
| `rank` | 整数 | 否 | 名次，1 最好；不写就按数组里的先后 |
| `why` | 文字 | 否 | 为什么排这里（一段话，介绍都写这里） |
| `area` | 文字 | 否 | 在哪 / 离工地多远，例如 `15 mi · 25 分钟`（手机卡上一行显示：星级 · 评价条数 · 英里 · 车程，写长了会被截） |

vendor 的编号 App 按先后编成 `HV1`、`HV2`…。**vendor 编号只在一张卡里唯一**（别的卡也可能有 `HV1`）。

**最小例子**（往项目 #6 的第 1 件事 #6.1 加一张卡）：

```json
{"schema": 2,
 "projects": [{"number": 6, "jobs": [{"job": 1, "items": [{"title": "Call for door repair quote"}]}]}]}
```

**同一地址的新事**（项目 #6 下面新建一件事）：

```json
{"schema": 2,
 "projects": [{"number": 6, "jobs": [{"title": "Restroom faucet leak", "items": [{"kind": "quote", "title": "Call plumbers for quote"}]}]}]}
```

**完整例子**（新项目 + 一件事 + 一张问报价的卡 + 两家 vendor）：

```json
{
  "schema": 2,
  "from": "myagent",
  "raw": "123 Main St storefront door won't close, please get quotes. Store contact Pat Example (555) 010-0001.",
  "projects": [
    {
      "name": "Springfield Example Store",
      "address": "123 Main St, Springfield, IL 62701",
      "storeName": "Example Store #1234, Main St",
      "newStore": false,
      "siteContact": "Pat Example",
      "sitePhone": "(555) 010-0001 ext. 3",
      "jobs": [
        {
          "title": "Storefront door repair",
          "wo": "WO-0001",
          "issue": "店面玻璃门关不严，门底下的转轴好像锈死了，白天一直开着，比较急。",
          "nextStep": "今天打电话问两家门店维修的报价",
          "items": [
            {
              "kind": "quote",
              "title": "Call door vendors for repair quote",
              "due": "2026-11-06",
              "rush": true,
              "note": "Storefront door will not close; bottom pivot may be seized.",
              "market": "约 $400–900（换转轴 + 调门，人工为主）；超过 $1,200 偏贵（估）",
              "sms": "Hi, storefront door repair request at 123 Main St, Springfield, IL 62701: the door will not close, need a tech to take a look. Please reply with your availability and a quote.",
              "vendors": [
                {
                  "name": "Example Door Co.",
                  "phone": "(555) 010-0011",
                  "email": "office@example.com",
                  "website": "https://example.com/door-co",
                  "address": "45 Oak Ave, Springfield, IL 62702",
                  "rating": 4.7, "reviews": 86, "rank": 1,
                  "why": "做商用门维修 20+ 年（1999 年起），评价多分高，近。",
                  "area": "6 mi · 12 分钟"
                },
                {
                  "name": "Sample Glass & Hardware",
                  "phone": "(555) 010-0012",
                  "rating": 4.3, "reviews": 21, "rank": 2,
                  "why": "做玻璃和五金，评价少一些。",
                  "area": "14 mi · 25 分钟"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

**只换池子**（#6.1 挪进 Quoting）：`{"schema":2,"projects":[{"number":6,"jobs":[{"job":1,"pool":"Quoting","items":[]}]}]}`

**v1 旧格式怎么收**（没有 `schema`，卡在项目 `items` 里；还没有事件的已有项目同「新项目」）：

| 旧文件写的 | App 怎么收 |
|---|---|
| 新项目 + `items` | 建项目 + 一件事（标题 = 项目 `name`），卡都进这件事 |
| 已有项目 + `items` | 项目只有一件没结的事（或总共只有一件事）：卡进它；多件：卡进「未分单」，不猜 |
| 已有项目 + 空 `items` + 项目信息栏 | 照旧只补空栏 |
| 已有项目 + `pool` / `issue` | 只有一件没结的事（或总共一件）就套到它上；多件就不动，记进 `phone/edits.json`（`invalid`，「这个项目有 N 件事，要写 job」） |

「结了」= 这件事的池子是 Done。项目里有几件事时，请用 v2 写明 `job`。

### 4.2 照片：`inbox/photos/<批次名>.json` + iCloud 里的照片

照片放在 iCloud Drive 里 Site Info 备份根目录（有 `purchases-sync.json` 的那一层）下的 `收件箱照片/<批次名>/`，一批一个文件夹，文件名别用中文。jpg / jpeg / heic / heif / png 都行；**视频不收**（写进清单 App 也跳过）。等 iCloud 把照片传上去，再推清单。**代理拿不到这个 iCloud 文件夹就不用这一条。**

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `folder` | 文字 | **必填** | `收件箱照片/` 下的批次文件夹名 |
| `projects` | 数组 | **必填** | 每个项目的照片 |
| `from` | 文字 | 否 | 你是谁 |

`projects[]`：`number` / `id` / `name` / `address`（认项目的规则同 4.1，推荐写 `number`；刚建、还没编号的新项目写 `name` + `address`，要和派单文件里一字不差）和 `photos`（必填，数组）。

`photos[]`：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `file` | 文字 | **必填** | 批次文件夹里的文件名 |
| `caption` | 文字 | 否 | 一句说明，相册里显示在照片上方 |
| `takenAt` | 文字 | 否 | 拍摄日期 `yyyy-MM-dd`（或带时间的 ISO 8601）；不写用照片里记的 |

- App 把照片收进项目相册的「收到的照片」一组。照片还没从 iCloud 下载到手机、项目还认不出来的，清单留着，下次再收，不会丢也不会重复收。

最小例子：

```json
{"folder": "20261105-2030-myagent-springfield",
 "projects": [{"number": 6, "photos": [{"file": "1.jpg"}]}]}
```

完整例子：

```json
{"from": "myagent", "folder": "20261105-2030-myagent-springfield",
 "projects": [
   {"number": 6, "photos": [
     {"file": "1.jpg", "caption": "门底部转轴锈死，店员发来的", "takenAt": "2026-11-05"},
     {"file": "2.heic", "caption": "报价截图"}
   ]},
   {"name": "Springfield Example Store", "address": "123 Main St, Springfield, IL 62701", "photos": [{"file": "3.jpg"}]}
 ]}
```

### 4.3 改已有的卡：`inbox/edits/<yyyyMMdd-HHmmss>-<代理名>-<短名>.json`

电脑和手机都能改同一张卡、同一件事，**按栏比时间，后改的赢**。一次改动一个文件；文件按文件名先后收，一个文件里按 `at` 先后套。

顶层：`{"from": "...", "ops": [ ... ]}`。`ops` 必须是数组，否则整个文件当读不出来。`from` 可不写。

每一条 op：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `at` | 文字 | **必填** | 这次改动的时间（UTC ISO 8601），冲突就按它比；没写或读不出来这一条作废 |
| `project` | 整数或文字 | **必填** | 项目编号：`10` / `"10"` / `"#10"`，或项目的 UUID。**只认这两种，不按名字 / 地址认** |
| `field` | 文字 | **必填** | 改哪一栏（见下表） |
| `value` | 看栏 | 看栏 | 新的值；`null` = 清空 |
| `job` | 整数或文字 | 改一件事时必填 | 事件序号（#6.2 的 `2`）或事件 id（`J1`、`WJ1`…）；`addJob` 时写你定的新 id |
| `item` | 文字 | 改卡、vendor 时必填 | 卡的编号（`phone/followups/<项目 id>.json` 里的 `id`：`F1`、`PF1`、`H1`…） |
| `vendor` | 文字 | 改 vendor 时必填 | vendor 的编号（`V1`、`PV1`、`HV1`、`WV1`…） |

**能改的栏**

| 级别（写哪个） | field | value |
|---|---|---|
| 项目（不写 job / item） | `name` | 项目名（不能空） |
| 项目 | `note` | 项目备注，整段替换；空 / `null` = 删掉 |
| 项目 | `siteContact`、`sitePhone` | 现场联系人名字 / 电话，整段替换；两栏共用一个时间比较 |
| 项目 | `storeName` | 门店名，整段替换 |
| 项目 | `newStore` | `true` / `false` / `null`（不标） |
| 项目 | `addJob` | 建一件事：`job` 写你定的 id（建议 `WJ1`、`WJ2`…，项目里不重复），`value` = `{"title": "…"}`，可加 `pool` / `nextStep` / `issue` / `wo`；同一 id 已经有了当加过了 |
| 项目 | `mergeInto` | **还不支持**（记成套不上） |
| 项目 | `pool`、`nextStep`、`issue`（旧写法） | 项目只有一件没结的事（或总共一件）就套到它上；多件记成套不上（「要写 job」）。还没有事件的项目照旧记在项目上 |
| 一件事（写 job，不写 item） | `pool` | `Request` / `Scheduled` / `Quoting` / `WIP` / `Done`（同 4.1 的写法）或 `null` |
| 一件事 | `nextStep`、`issue`、`wo` | 整段替换；空 / `null` = 清掉 |
| 一件事 | `title` | 事件名（不能空） |
| 一件事 | `log` | 往这件事上加一笔（见下面「跟进记录」） |
| 一张卡（写 item） | `done`、`rush` | `true` / `false`（`rush` 写 `null` 当 `false`；`done` 不能写 `null`） |
| 一张卡 | `due` | `yyyy-MM-dd`，或 `null` 清掉（写别的格式、写空字符串都算套不上） |
| 一张卡 | `title`（不能空）、`note`、`sms`、`amount`、`who`、`phone`、`email` | 文字（`amount` 只留数字；`sms` / `note` 换行照留）。`brief` 写了照收、不显示 |
| 一张卡 | `job` | 把卡挪到另一件事（序号或 id）；`null` = 挪进「未分单」 |
| 一张卡 | `log` | 往这张卡上加一笔（见下面「跟进记录」） |
| 一张卡 | `addVendor` | `value` 写 `{"name": "…", "phone": "…", "email": "…", "contact": "…"}`（`name` 必填，其余可不写）；`vendor` 写你定的编号（建议 `WV1`、`WV2`…，这张卡里不重复），不写 App 自己编；同一编号已经有了就当加过了 |
| 一家 vendor（写 item + vendor） | `status` | `emailed` / `texted` / `called`（加联系记号，见第 5 节）；`noanswer` / `quoted` / `declined` / `chosen`（结果）；或 `null` 清掉结果 |
| 一家 vendor | `quote`、`note`、`contact`、`myPhone`、`myEmail` | 文字（`note` 整段替换，只放对方说的话；`quote` 只留数字，范围照原样） |

- **要清空，请写 `null`**。文字栏写空字符串也能清；但 `pool`、`due`、`status`、`newStore`、`done` 写空字符串是「套不上」。
- `status` 的写法也认显示名（`Emailed`、`没接`…）、`发过email`、`发过短信`。
- `chosen` 和手机上点「定这家」一样：这张问报价的卡做完，另加一张「付款：<vendor>」；从 `chosen` 改成别的等于取消。
- **不能通过 edits 改**：卡的 `kind`、`market`、`smsMine`、vendor 的名字 / 星级 / 评价 / 名次 / 为什么 / 在哪、删 vendor、删卡、删事件、合并项目。`kind`、`market`、vendor 的名字 / 星级 / 评价 / 名次等走 4.4 的电脑整理；`smsMine`、删卡、删事件只能用户在手机上做。
- `rejectedEdits` 里能看到没套上的原因（见 4.6）。

**跟进记录（`log`）**：`value` 可以是一句话，也可以是一个对象：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `text` | 文字 | **必填** | 一句话说清这件事 |
| `at` | 文字 | 否 | **事情发生的时间**（只写日期也行）；不写用 op 的 `at`（op 的 `at` 是你推的时间） |
| `kind` | 文字 | 否 | `call` / `sms` / `email` / `file` / `quote` / `visit` / `decision` / `payment` / `note`；不写或不认识当 `note` |
| `who` | 文字 | 否 | 对方名字或公司；说的是某一家 vendor 就写 vendor 名 |
| `dir` | 文字 | 否 | `in` 对方来的 / `out` 我发出去的 |
| `files` | 文字数组 | 否 | 文件短名：`quote`、`COI`、`W-9`、`invoice`、`license`、`drawing`、`receipt` |
| `amount` | 文字或数字 | 否 | 金额，只留数字 |
| `vendor` | 文字 | 否 | 这张卡里的 vendor 编号；vendor 编号只在一张卡里唯一，所以要和同一条 op 的 `item` 一起写 |

- 只加不改，不比时间；同一时间同样的字不重复加。写在事件上（写 `job`）还是卡上（写 `item`）都行：手机上一件事的跟进记录 = 事件的 + 它下面每张卡的，新的在上，两家以上 vendor 时能按 vendor 筛。
- 写什么见 5.4。

最小例子：

```json
{"ops": [
  {"at": "2026-11-07T15:03:30Z", "project": 6, "job": 1, "field": "pool", "value": "WIP"}
]}
```

完整例子：

```json
{"from": "myagent", "ops": [
  {"at": "2026-11-07T15:02:11Z", "project": 6, "item": "H1", "vendor": "HV1", "field": "status", "value": "quoted"},
  {"at": "2026-11-07T15:02:40Z", "project": 6, "item": "H1", "vendor": "HV1", "field": "quote", "value": "850"},
  {"at": "2026-11-07T15:02:50Z", "project": 6, "item": "H1", "field": "log",
   "value": {"at": "2026-11-07", "kind": "quote", "vendor": "HV1", "dir": "in", "amount": "850", "text": "Example Door Co. 报价 $850，含料"}},
  {"at": "2026-11-07T15:03:05Z", "project": 6, "item": "H1", "vendor": "HV1", "field": "status", "value": "chosen"},
  {"at": "2026-11-07T15:03:30Z", "project": 6, "job": 1, "field": "pool", "value": "WIP"},
  {"at": "2026-11-07T15:03:45Z", "project": 6, "field": "note", "value": "store manager: pat@example.com\n等房东回复"},
  {"at": "2026-11-07T15:03:50Z", "project": 6, "job": 1, "field": "nextStep", "value": "周四前确认 Example Door Co. 的上门时间"},
  {"at": "2026-11-07T15:04:00Z", "project": 6, "job": 1, "field": "log",
   "value": {"at": "2026-11-07", "kind": "file", "who": "Example Door Co.", "dir": "in", "files": ["COI", "W-9"], "text": "发来 COI + W-9"}},
  {"at": "2026-11-07T15:04:20Z", "project": 6, "item": "H1", "vendor": "WV1", "field": "addVendor",
   "value": {"name": "Sample Glass & Hardware", "phone": "(555) 010-0012"}},
  {"at": "2026-11-07T15:04:30Z", "project": 6, "job": "WJ1", "field": "addJob",
   "value": {"title": "Restroom faucet leak", "pool": "Request", "issue": "男卫生间水龙头一直滴水。"}},
  {"at": "2026-11-07T15:04:40Z", "project": 6, "item": "H2", "field": "job", "value": "WJ1"}
]}
```

### 4.4 电脑整理的项目跟进：`computer/项目跟进（电脑整理）.json`

整份重写、直接覆盖原文件。顶层：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `version` | 文字（ISO 8601） | **必填** | 这次整理的时间。**每次都要比上次新**（按秒比），不然手机不合并 |
| `projects` | 数组 | **必填** | 要同步的项目 |
| `schema` | 文字 | 否 | 习惯写 `siteinfo-followups/2`（卡带 `job` 时）或 `siteinfo-followups/1`，App 不读 |

**项目**：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `id` | 文字（UUID） | **必填** | App 的项目编号（`phone/projects.json` 里的 `id`）。App 里没有这个编号的项目，就按 `name` / `address` 新建 |
| `name`、`address` | 文字 | 否 | 只在手机上还没有这个项目时用来新建 |
| `items` | 数组 | 否 | 这个项目完整的跟进卡 |
| `removed` | 文字数组 | 否 | 手机上有、这次想去掉的卡的编号 |
| `seen` | 对象：卡编号 → 时间 | 去掉卡时要写 | `removed` 里每张卡你读到的手机 `editedAt`，原样抄；手机在这之后又改过的不删 |

**卡**（`items[]`；一张写坏只丢这一张，一个项目写坏只丢这一个项目）：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `id` | 文字 | **必填** | 手机上已有的卡保留原来的编号（`F1`、`H1`…）；电脑新加的用 `PF1`、`PF2`…（项目里不重复、不复用，不要用手机已有的和 `deleted` / `retired` 里的）。不要用 `F…`、`H…` 开头自己造 |
| `title` | 文字 | **必填** | 同 4.1 |
| `kind` | 文字 | 否 | `quote` / `pay` / `collect` / `todo`（大小写不分）；不认识的：新卡当 `todo`，手机上已有的卡不改类型 |
| `who`、`phone`、`email`、`amount`、`due`、`note`、`sms` | 文字 | 否 | 同 4.1（`brief` 不用写） |
| `job` | 文字或整数 | 否 | 放进哪件事：事件 id 或序号（见下面合并规则） |
| `market` | 文字 | 否 | 市场价。这一栏是电脑的：**手机上改过这张卡也照样换成你写的**；`null` 清空 |
| `rush` | 布尔 | 否 | `true` 加急；`false` / `null` 取消 |
| `done` | 布尔 | 否 | 做完了。不确定就照抄手机上的 |
| `seen` | 文字（时间） | 手机上已有的卡要写 | 你读到的手机上这张卡的 `editedAt`，原样抄；没有 `editedAt` 的不写 |
| `vendors` | 数组 | 否 | 问报价的几家（见下） |
| `log` | 数组 | 否 | 电脑这边的进展：`[{"at": "2026-11-03", "text": "邮件：发票 #1042，Net 15"}]`，`at` 和 `text` 都必填（这里只认这两栏；要带 `kind`、`files` 等走 4.3）；手机上已有同一天同样文字的不重复加 |

**vendor**（`vendors[]`）：`id`（必填；电脑加的用 `PV1`…，手机上加的 `V…` 照抄）、`name`（必填）、`phone`、`email`、`contact`、`website`、`address`、`rating`、`reviews`、`rank`、`why`、`area`，含义同 4.1。手机记的 `status` / `quote` / `note` / `myPhone` / `myEmail` / `contacted` **不用写（写了也不认）**，手机会留着。

**合并规则**（手机按这些合并）：

- 卡的匹配靠 `id`。手机上已有的卡：如果手机上最后改它的时间（`editedAt`）**不比 `seen` 晚**，就用你写的；你**写了的栏**才改，没写的栏不动，写成 `null` 的清空（`title` 永远更新）。手机在你读之后又改过的，手机留自己的，只补你写的 `sms`（手机上空着时）、新加的 vendor 和你的进展。
- 你没写进 `items`、也没写进 `removed` 的手机卡，手机留着。手机上删掉的卡（`deleted`）、去掉的卡（`retired`）不要再写回去。
- vendor：名字、电话、星级、名次等按你写的换（**你没写的栏不清掉手机上的值**）；你没再列的 vendor，手机上加的、已经联系过 / 记过报价的会留着，其他的会从卡上去掉。
- **卡放进哪件事**：新卡写了 `job` 就放进那件事（那件事还没建出来的，比如 `addJob` 还在 `inbox/` 里排着，卡先在「未分单」，事件建好按 id 自动进去）；新卡没写 `job`：项目只有一件没结的事（或总共只有一件事）就放它，否则进「未分单」；项目还没有事件的，手机建 `J1` 装进去。**已有的卡没写 `job` 不动它在哪件事**，写了就挪过去。
- 项目名、备注、现场联系人、门店名这些项目级的栏，和**事件**（建事件；改事件的池子、下一步、Issue、标题、工单号；往事件上记一笔）**都不在这个文件里**，要改走 4.3。
- 手机上删掉的项目（`phone/purchases-sync.json` 的 `deletedProjects`）不要再写；手机在等「从备份恢复」的项目先不合并。
- 解析失败（JSON 写坏、没有 `version`）整份不合并，手机上会提示「电脑整理的跟进读不出来」。

最小例子：

```json
{"version": "2026-11-04T22:05:00Z",
 "projects": [{"id": "00000000-0000-4000-8000-000000000001",
               "items": [{"id": "PF1", "title": "Call Example Door Co. for a quote"}]}]}
```

完整例子：

```json
{
  "schema": "siteinfo-followups/2",
  "version": "2026-11-04T22:05:00Z",
  "projects": [
    {
      "id": "00000000-0000-4000-8000-000000000001",
      "name": "Springfield Example Store",
      "address": "123 Main St, Springfield, IL 62701",
      "items": [
        {"id": "PF1", "job": "J1", "kind": "quote", "title": "问转轴更换报价",
         "due": "2026-11-05", "market": "约 $400–900（估）",
         "note": "玻璃对开门，两个转轴锈死；白天随时可进。",
         "sms": "Hi, storefront door repair request at 123 Main St, Springfield, IL 62701: the door will not close.",
         "done": false,
         "vendors": [
           {"id": "PV1", "name": "Example Door Co.", "phone": "(555) 010-0011", "rating": 4.7, "reviews": 86, "rank": 1,
            "area": "6 mi · 12 分钟", "why": "做商用门维修 20+ 年，评价多分高"},
           {"id": "PV2", "name": "Sample Glass & Hardware", "phone": "(555) 010-0012", "rating": 4.2, "reviews": 9, "rank": 2,
            "area": "14 mi · 25 分钟", "why": "能配五金件，评价少"}
         ]},
        {"id": "F1", "kind": "pay", "title": "付技师现场费", "who": "Sam Sample", "amount": "150", "done": false,
         "seen": "2026-11-05T14:02:11Z",
         "log": [{"at": "2026-11-03", "text": "邮件：发票 #1042，Net 15"}]}
      ],
      "removed": ["F2"],
      "seen": {"F2": "2026-11-04T15:17:01Z"}
    }
  ]
}
```

### 4.5 电脑整理的采购清单：`computer/采购清单（电脑整理）.json`

同样整份重写、直接覆盖。顶层 `version`（必填，同上）、`projects`（必填）、`schema`（可不写）。

**这个文件解析比跟进那份严**：任何一项的类型不对（比如 `quantity` 写成数字），整份都读不出来。写完用 JSON 解析器检查一遍。

**项目**：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `id` | 文字（UUID） | **必填** | 项目编号，同 4.4 |
| `name`、`address` | 文字 | 否 | 只在手机上还没有这个项目时用来新建 |
| `items` | 数组 | 否 | 这个项目完整的清单，**数组的顺序就是手机上显示的顺序** |
| `removed` | 文字数组 | 否 | 手机上有、这次去掉（不用买了）的项的编号 |
| `merged` | 对象：被合掉的编号 → 留下的编号 | 否 | 重复项合并；收据和「已买」跟着挪到留下的那项；留下的那项必须在 `items` 里 |
| `seen` | 对象：编号 → 时间 | 有 `removed` / `merged` 时要写 | 这些编号你读到的手机 `editedAt`，原样抄；手机在这之后又改过的不删 |

**项**（`items[]`）：

| 字段 | 类型 | 必填 | 含义 |
|---|---|---|---|
| `id` | 文字 | **必填** | 手机上来的保留原编号（`B1`…）；电脑新加的用 `PC1`、`PC2`…（项目里不重复、不复用） |
| `name` | 文字 | **必填** | 名字，短（30 字以内），细节放 `spec` / `note` |
| `quantity` | 文字（**只认文字**） | 否 | 数量，原样文字：`"10"`、`"100 ft"` |
| `spec`、`note`、`link` | 文字 | 否 | 规格、备注、购买链接 |
| `keywords` | 文字数组 | 否 | 收据上可能印的英文写法，2–6 个：型号、商店收据上的缩写、品牌 + 规格。有关键词的项，手机只按名字和关键词对收据；太泛的单个词容易误勾 |
| `done` | 布尔 | 否 | 已经买了。不确定就照抄手机上的 |
| `seen` | 文字（时间） | 手机上来的项要写 | 你读到的手机上这项的 `editedAt`，原样抄；新加的项不写 |

合并规则：同 4.4（手机上在你读之后改过的以手机为准，只补关键词；你没列、也没 `removed` 的手机项留着；手机上删掉的项 / 项目不要写回去）。

最小例子：

```json
{"version": "2026-11-04T21:05:00Z",
 "projects": [{"id": "00000000-0000-4000-8000-000000000002",
               "items": [{"id": "PC1", "name": "Door closer"}]}]}
```

完整例子：

```json
{
  "schema": "siteinfo-purchases/1",
  "version": "2026-11-04T21:05:00Z",
  "projects": [
    {
      "id": "00000000-0000-4000-8000-000000000002",
      "name": "Springfield Example Store",
      "address": "123 Main St, Springfield, IL 62701",
      "items": [
        {"id": "B1", "name": "Door pivot set", "quantity": "2", "spec": "Example Brand EP-100, bottom pivot",
         "link": "https://example.com/p/ep-100", "keywords": ["EP-100", "PIVOT SET"],
         "done": false, "seen": "2026-11-04T15:17:01Z"},
        {"id": "PC1", "name": "Weatherstrip", "quantity": "1 roll", "keywords": ["WSTRIP"], "done": false}
      ],
      "removed": ["B5"],
      "merged": {"B4": "PC1"},
      "seen": {"B5": "2026-11-04T15:17:01Z", "B4": "2026-11-04T15:16:47Z"}
    }
  ]
}
```

### 4.6 App 写回 `phone/` 的文件（只读，用来对状态）

- **`projects.json`**：数组，每个元素是一个项目：`id`（UUID）、`name`、`address`（用户输入 / 改过的，以它为准）、`number`（手机上的 #编号）、`createdAt`，另有 `gpsAddress`、`addressByUser`、`latitude` / `longitude` 等；字段不全，未逐个确认的当没有。
- **`followups/<项目 id>.json`**：这个项目的项目跟进。
  - 项目级：`schema`（`2` = 有事件）、`jobs`（事件）、`deletedJobs`（手机删掉的事件 id）、`lastJobSeq`、`items`（卡，平铺在这里）、`deleted`（手机删掉的卡编号）、`retired`（电脑去掉的卡编号）、`projectNote`、`projectNoteAt`、`siteContact`、`sitePhone`、`siteContactAt`、`storeName`、`storeNameAt`、`newStore`、`newStoreAt`。
  - 项目上的 `pool` / `poolSetAt`、`nextStep` / `nextStepAt`、`issue` / `issueAt`：有事件的项目里是 App 写的**汇总，只读，以事件为准**（`pool` = 没结的事里最靠前的池子，全结了是 `done`；`nextStep` / `issue` 多件事时每件一行，前面带「.1 」「.2 」）。没有事件的项目照旧是项目自己的。
  - 事件（`jobs[]`）：`id`（手机建的 `J1`…，你建的 `WJ1`…；项目里唯一，删了不复用）、`seq`（给人看的序号，#6.2 的 2，不复用）、`title`、`pool`（`findVendor` / `scheduled` / `waiting` / `wip` / `done`；没有 = Request）、`poolSetAt`、`nextStep`、`nextStepAt`、`issue`、`issueAt`、`wo`、`log`、`createdAt`、`editedAt`、`fieldEditedAt`。池子是 `done` 的算「结了」。
  - 卡：`id`、`job`（属于哪件事；没有或指向不存在的事件 = 「未分单」）、`kind`、`title`、`who`、`phone`、`email`、`amount`、`due`、`note`、`sms`（原稿，AI 写的）、**`smsMine`（用户在手机上自己改的那篇，只归手机：电脑只读不写，edits 里写它手机不认）**、`market`、`vendors`、`calledAt`、`payItemID`、`done`、`doneAt`、`rush`、`log`、`source`、`createdAt`、`editedAt`、`fieldEditedAt`（栏名 → 最后改的时间）。旧卡可能还有 `brief`，手机不显示。
  - `log`（卡上、事件上同一种）：`[{at, text, source, kind, who, dir, files, amount, vendor}]`，`source`：`phone` / `computer` / `agent` / `web`，其余同 4.3「跟进记录」，可能没有。
  - vendor：`id`、`name`、`phone`、`email`、`myPhone`（用户自己填的真号码，拨打用它）、`myEmail`、`contact`、`website`、`address`、`rating`、`reviews`、`rank`、`why`、`area`、`status`、`quote`、`note`、`calledAt`、`source`、`fieldEditedAt`、`contacted`。
  - `contacted`：数组，`"called"` / `"texted"` / `"emailed"` 的任意组合，三样独立、可以同时有；`status` 只放结果：`noanswer` / `quoted` / `declined` / `chosen` 或没有。**看某家联系过没有，要同时看 `contacted` 和 `status`。**
  - 时间字段都是 ISO 8601。
- **`purchases/<项目 id>.json`**：这个项目的采购清单：`items`（`id`、`name`、`quantity`、`spec`、`note`、`link`、`keywords`、`done`、`doneAt`、`receipts`、`source`、`createdAt`、`editedAt`、`doneByReceipt`）、`receipts`（收据记录，图片不在 GitHub）、`deleted`、`retired`。
- **`followups-sync.json`**：`applied`（已合并的电脑整理版本）、`appliedAt`、`appliedBuild`、`message`、`awaitingRestore`。**`purchases-sync.json`**：同样的 `applied` / `appliedAt` / `message` / `awaitingRestore`，另有 `deletedProjects`（手机上删掉的项目 id，**不要再写回去**）和 `restoreDeclined`。
- **`inbox-sync.json`**：`{"seen": [...], "photoFiles": [...]}`。`seen` 是收过的文件名：派单是文件名，照片清单是 `photos/<文件名>`，改卡是 `edits/<文件名>`。`photoFiles` 是已收的照片，写法 `<清单文件名>|<照片文件名>`。
- **`edits.json`**：改卡收得怎么样：

  ```json
  {"files": [{"file": "20261107-150211-myagent-h1.json", "from": "myagent", "receivedAt": "2026-11-07T15:05:00Z",
              "applied": 5, "unchanged": 0, "phoneNewer": 1, "invalid": 0}],
   "rejectedEdits": [{"file": "20261107-150211-myagent-h1.json", "index": 2, "kind": "phoneNewer",
                      "reason": "手机上 11月7日 10:05 又改过这一栏，留手机的",
                      "phoneAt": "2026-11-07T15:05:00Z", "receivedAt": "2026-11-07T15:05:00Z", "op": {"原样的那一条": "…"}}]}
  ```

  `kind`：`phoneNewer`（被手机上更新的改动盖掉；带 `phoneAt`）/ `invalid`（套不上：项目认不出、没有这张卡、栏名不对、值不对，`reason` 写原因）。`index` 是这条 op 在 `ops` 里的位置（从 0 数）。新的在前，`files` 留最近 100 个，`rejectedEdits` 留最近 300 条。
- **`covers/<项目 id>.jpg`** + **`covers.json`**：项目卡的封面，和手机上显示的同一张（相册最早一张；没有照片就是地址的 Apple 地图街景），640×360 横图。`covers.json`：`{"<项目 id>": {"kind": "photo" 或 "look", "updatedAt": "…", "file": "covers/<项目 id>.jpg"}}`；不在里面的项目没有封面。

## 5. 规则

### 5.1 合并 / 冲突怎么算

- **每一栏各记各的最后改动时间**。手机把每张卡、每家 vendor、每件事的每一栏最后改的时间记在 `fieldEditedAt`，事件的池子、下一步、Issue 另有 `poolSetAt`、`nextStepAt`、`issueAt`，项目级的栏另有 `projectNoteAt`、`siteContactAt`（姓名和电话共用）、`storeNameAt`、`newStoreAt`。
- **改卡（edits）**：套之前比。手机上这一栏最后改的时间比 op 的 `at` 晚 1 秒以上，就**留手机的、不套**（记进 `rejectedEdits`，`kind` 是 `phoneNewer`）；否则套上，并把这栏的时间记成 `at`。套上的每一条在那张卡的进展里加一笔（`source: "web"`）。例外：`log`、`addVendor`、`addJob` 不比时间；vendor 的 `status` 写 `emailed` / `texted` / `called` 是**加联系记号**，只加不盖，也不比时间；同一个记号已经有了算「没变化」。
- **电脑整理（computer/）**：靠 `version` 判断新旧（按秒，必须比上次已合并的大），再按卡比 `editedAt` 和你抄回来的 `seen`（见 4.4、4.5）：手机在你读之后又改过的，手机的赢。App 同时看 iCloud 备份根目录里同名文件和 GitHub 的 `computer/`，`version` 新的那份生效；只用 GitHub 的话，别在 iCloud 里放同名文件。读 GitHub 失败（断网、钥匙不对）的那一轮不合并。
- **派单（inbox）**：只加不改。已有的卡不动；项目上的信息栏（联系人、门店名、新店老店）和已有事件的 Issue、工单号、下一步只补空栏。
- **联系记号**：`Called` / `Texted` / `Emailed` 是三个独立记号，可以同时有，互不覆盖；`status` 里的 `emailed` / `texted` / `called` 只是给这家加记号，不会盖掉已有的结果（`quoted` 等）。
- **别的细节**：卡的编号、事件的 id 和序号一个项目里唯一，删了也不复用；vendor 的编号只在一张卡里唯一；手机上删掉的卡 / 事件 / 项目别写回去；手机上有、电脑没提的卡手机留着。
- **代理自己的写法**：派单、改卡的文件推了就别改、别删；写错了就推一个新文件补，并告诉用户手机上要手动删掉哪张错的卡（App 不会因为你推新文件而删卡）。

### 5.2 五个池子

**每件事**在手机上放进五个池子之一（池子页一件事一张卡），**纯手动**：App 不会按进度自己挪，只有用户在手机上拖，或者你在派单 / 改卡里给这件事写 `pool` 才换。

| 池子 | 内部值 | 意思 |
|---|---|---|
| Request | `findVendor` | 还没联系 vendor（新项目默认在这里） |
| Scheduled | `scheduled` | 约好 vendor 去看现场，还没去 |
| Quoting | `waiting` | vendor 看过现场还没报价，或者报了价还没定 |
| WIP | `wip` | 定了谁做，在做 / 在付款收款 |
| Done | `done` | 都做完了 |

建议：新单不写 `pool`；只在用户让你挪、或者你在替用户办这一件事、进度明显变了（报价到了、定了谁、全办完）时才写，并在回用户的话里说一声挪到哪了（带上 #6.2 这种编号）；拿不准就问用户。一个项目有几件事时，`pool` 一定写在那件事上（写 `job`）。没有卡、也没放过池子的事件不进池子页。

### 5.3 找 vendor（建议做法）

这是原作者自己的业务习惯，**你可以不照做**。要做的话，字段这样填：

- 问报价那张卡写 `vendors`，一般 5 家，**按优不优质从上到下排好**（`rank` 1 最好），用户再一家家打电话。同一件问报价的事是一张卡，几家 vendor 都放在它的 `vendors` 里，不拆成几张。
- 每家 `name`、`phone` 建议都写；`email` 只抄商家页或官网上公开写着的，没有就不写；`rating`、`reviews` 只写**这次真查到的数**，查不到就不写，别编；`area` 写离工地多少英里、开车多久（例 `15 mi · 25 分钟`），不写城市；`why` 一段话讲清这家做什么、做了多少年、为什么排这里，**介绍都写在 `why`，不要往 vendor 的 `note` 里写介绍**（`note` 留给电话里对方说的话）。
- 排名看：对不对口 > 评价条数、星级和开业年头 > 远近；评价很少的往后放；连锁大公司可以列一家当备选，排后面。
- 先翻 `phone/followups/*.json` 里以前用过的：`status` 是 `chosen` 的是定过、做过的，`quoted` 是报过价的，`declined` 是不做的（别再列）；对方名字用 `contact`，真号码用 `myPhone`，邮箱用 `myEmail`。同一工种、离新工地近的，定过、做过的排最前面，`why` 里写明。
- 一张卡可以带的其他信息：`sms`（短信稿；用户给了原文就一字不改照抄，没给就写一段短的英文，第一句直接说是什么活的 request + 地址）、`market`（这活当地大概多少钱，一两句，最后写「（估）」）。电话稿 `brief` 不用写。
- 事件的 `nextStep`（这件事的下一步）：**只写马上要做的那一件事，一句话**。

### 5.4 跟进记录写什么

**只记关键节点**，太琐碎的不记。手机上照样全部显示，记多了反而找不到要紧的。

- **记**：收到 / 发出文件（COI、W-9、invoice、图纸…，`kind: file` + `files`）；约看现场（写哪天）/ 看过现场（`visit`）；收到报价（`quote` + `amount`）；决定（定了哪家、改范围、暂停，`decision`）；付款 / 收款（`payment`）。
- **不记**：打了没接、催了一下、草稿存了、例行状态。
- 每条都写 `kind`；说的是某一家 vendor 的，写 `who`（vendor 名），或 `vendor` + 同一条 op 的 `item`。
- 手机事件页顶上有一排要件（quote · COI · W-9 · invoice · 付款），按**定了的那家 vendor** 的记录里的 `files` / `kind` 打勾。所以收到文件时记一笔，带上 `files` 和 `who`（或 `vendor`）。

### 5.5 不要做的事

- 不改、不删已经推到 `inbox/` 的文件；不往 `inbox/` 里推测试文件（App 会把每个 `.json` 当真的派单收进来）。
- 不写 `phone/`（App 下次推会盖掉）。派单类代理不要往 `inbox/` 以外的地方写，`computer/` 只给「电脑整理」用。
- 不写任何密码、钥匙、token、账号、税号到仓库里（仓库虽然是私有的，也不放）。
- 不用手机上那把 token。
- 不编评价、星级、邮箱、电话、地址、报价。
- 不拿旧的 `version` 覆盖 `computer/` 里的文件。
- 不对 `phone/followups/` 里没有的卡写 edits（会记成「套不上」）；不把手机上删掉的卡 / 项目写回去。
- 不要给 `inbox/` 写子文件夹里的派单（只认 `inbox/` 这一层的 `.json`）。
- 同一个地址不要另建项目：已有项目写 `number`，新的事用 `jobs` 加在它下面。
- 不写 `mergeInto`（还不支持）。

## 6. 版本要求

**App build 80 及以上**：现场联系人、门店名、Issue、新店老店、`nextStep`、Scheduled 池子、`emailed` / `texted` / `called` 三个联系记号、`smsMine`、封面、`edits.json`、仓库名自己填。

**build 83 及以上**：一个地址下面多件事（v2 派单 `schema: 2` + `jobs`、op 的 `job`、`addJob`、`name`、卡的 `job`、跟进记录的 `kind` / `who` / `dir` / `files` / `amount` / `vendor`）；v1 旧格式照收。更早的 build 认不出其中一部分字段，会把那一条记成「套不上」或丢掉。
