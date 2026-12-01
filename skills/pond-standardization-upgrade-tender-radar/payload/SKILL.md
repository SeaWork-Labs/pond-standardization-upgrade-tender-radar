---
name: "pond-standardization-upgrade-tender-radar"
version: "1.0.0"
display_name: "池塘标准化改造招投标商机雷达"
display_name_en: "Pond Standardization Upgrade Tender Radar"
description_zh: "查询池塘标准化改造、清淤护坡、进排水、尾水治理及养殖设施提升相关招中标线索。默认全国近30天第1页，按需核验池塘面积、清淤、护坡、防渗、进排水、闸门、泵站、道路、电力、增氧、投饲、养殖养殖尾水治理、施工范围、验收和金额口径。区分淡水池塘、稻渔综合种养、标准化养殖园区和渔业基地改造。不把水产饲料、苗种采购、单纯设备采购或无明确池塘改造任务的工程默认归入。分析默认近6个月并披露样本边界，不补造改造规模、工程量、价格、工期或中标结论。"
description_en: "Find tender and award leads for pond standardization upgrades, dredging, embankment, water intake and discharge, tailwater treatment, and aquaculture-facility improvement. Default to page one nationwide for the past 30 days. Verify pond area, dredging, embankment, seepage control, water systems, gates, pumping stations, roads, power, aeration, feeding, tailwater treatment, construction scope, acceptance, and price basis. Separate freshwater ponds, integrated rice-fish farming, standardized aquaculture parks, and fishery-base renovation. Exclude feed, fry procurement, standalone equipment, and notices without an explicit pond-upgrade task. Six-month analysis discloses sample limits and never invents scale, quantities, prices, schedules, or award findings."
description: "查询池塘标准化改造、清淤护坡、进排水、尾水治理及养殖设施提升相关招中标线索。默认全国近30天第1页，按需核验池塘面积、清淤、护坡、防渗、进排水、闸门、泵站、道路、电力、增氧、投饲、养殖养殖尾水治理、施工范围、验收和金额口径。区分淡水池塘、稻渔综合种养、标准化养殖园区和渔业基地改造。不把水产饲料、苗种采购、单纯设备采购或无明确池塘改造任务的工程默认归入。分析默认近6个月并披露样本边界，不补造改造规模、工程量、价格、工期或中标结论。"
examples_zh:
- "查询湖北近30天池塘标准化改造招投标商机，先展示第1页，并按清淤护坡、进排水、尾水治理和养殖设施提升分类。"
- "核验我提供的池塘标准化改造公告，整理池塘面积、清淤、护坡、防渗、进排水、泵站、道路、电力、施工范围、工期、验收和价格口径。"
- "分析池塘标准化改造招中标情况，未指定时间时默认近6个月，区分淡水池塘、稻渔综合种养、养殖园区和渔业基地改造，并说明样本覆盖与金额可比性限制。"
examples_en:
- "Find pond-standardization upgrade tenders in Hubei from the past 30 days, starting with page one and grouping dredging and embankment, water systems, tailwater treatment, and aquaculture-facility improvement."
- "Check my pond-standardization upgrade notice for area, dredging, embankment, seepage control, water systems, pumping stations, roads, power, construction scope, schedule, acceptance, and price basis."
- "Analyze pond-standardization upgrade tenders and awards, defaulting to the past six calendar months when unspecified, separating freshwater ponds, rice-fish farming, aquaculture parks, and fishery-base renovation while disclosing coverage and price comparability limits."
metadata:
  version: "1.0.0"
  data_source: "世舶招投标数据 API"
---
# 池塘标准化改造招投标商机雷达

## 定位与能力范围

面向畜牧兽医主管部门、池塘改造预防控制机构、养殖企业、宠物诊疗机构、池塘改造主体及池塘改造装备采购主体的池塘标准化改造采购、供应、冷链运输、配送、定点供应和免疫服务公告、中标结果、采购意向与有边界市场样本。优先处理用户提供的文件或链接；不代替产品选型、工程设计、动物防疫、环保审查、质量验收、仓储运输和供应商资格审查或投标资格审查。

- 默认`keyword`为`池塘标准化改造采购|池塘标准化改造采购|清淤护坡与进排水设施设备|动物免疫疫苗|猪用疫苗|禽用疫苗|牛羊疫苗|养殖机械设备|池塘改造设备|池塘改造装备|设备供货安装|设备配送|养殖尾水治理设备|设备验收|施工安装服务|池塘改造项目|非池塘改造项目|设备采购项目|池塘标准化改造供应商。竖线为OR；通用池塘标准化改造词必须核验工艺环节、疫苗实质任务和采购范围。
- 区分清淤护坡与进排水设施设备、养殖机械设备、池塘改造设备、池塘改造装备、强制免疫与非强制免疫、定点供应、养殖尾水治理和施工安装。
- 不把人用医疗设备、普通兽药、饲料、活畜禽采购、养殖场通风设备及无明确池塘标准化改造任务的项目默认归入；综合项目只有公告明确披露池塘标准化改造分项时才列为候选。
- 深度核验池塘标准化改造名称、用途、采购主体与池塘改造用途、数量单位、技术参数、材质、尺寸、功率、产能、自动化、控制系统、通信接口、安全防护、节能环保、安装位置和公用工程接口。所有参数只按公告记录。
- 核验供货边界、运输装卸、施工安装、配套工程、试运行、培训维保和交付周期、验收标准和付款条件；不自行判断品牌等同性、质量、价格和供应能力或达标。
- 不同物料、规模、工艺路线、自动化水平、设备配置、供货范围和安装条件不直接比价；预算、中标、合同及单价口径分开记录。

## 执行模式与默认范围

1. 找项目、查公告或查中标时走查询模式。未指定地域和时间，默认全国、执行日往前30个自然日（含执行日）、发布时间降序，只请求接口第1页，每页10条；说明实际日期、页次、原始条数和筛选后条数，第1页不是全部数据。
2. 用户提供公告、链接或文件时优先核验指定材料，不自动扩大到全国查询。列表阶段不为补齐技术参数逐条读取详情；用户选择项目或明确要求核验时，再读取对应详情、有效更正和必要附件。
3. 统计、对比或趋势分析未指定时间时，按Asia/Shanghai从执行日按日历回溯6个月；默认单批最多5页且最多5次请求。没有覆盖全部有效页面时只称“样本分析”，披露页数、记录数、去重及截断情况。
4. 用户明确要求下一页时，沿用原起止日期、地域、关键词、分类、排序和每页条数，只取目标下一页。结合已知公告ID与发布时间去重；没有可信续页依据时停止，不猜页码或日期。
5. 用户明确要求全部时，才在单批最多20页、20次请求及实际额度内继续；达到上限返回已有结果和未完成范围，不把截断样本称为全量。

## 随包查询入口

随包入口`scripts/query_bid.py`，需要Python 3.10+标准库及目标平台脚本执行权限；接口依据为[包内契约](references/bbiao-api-contract-v1.112.md)。接口文档v1.112来源与哈希已核实，但本包真实API、平台上传安装及授权后首查未验证。不自动安装依赖或读取作者桌面文件。

```text
python scripts/query_bid.py query --area 湖北
python scripts/query_bid.py analysis --area 湖北
python scripts/query_bid.py query --area 湖北 --keyword "池塘标准化改造采购|池塘标准化改造采购|清淤护坡与进排水设施设备" --dry-run
```

- 凭据仅从`BBIAO_API_KEY`读取，服务地址从`BBIAO_SERVER_URL`读取；未配置服务地址时使用已核实默认域名。`--dry-run`只显示无密钥请求计划，不读密钥、不联网。
- 首页请求使用`POST /outer-gateway/bid/SearchProjectForAI`，组合“招标信息,中标信息”；组件验证HTTP与业务状态、页码、记录、`hasNext`及页大小范围，并对安全的临时网络失败最多补试1次。
- 文档存在“请求10条而响应`pageNumber=0`”的兼容形状。关键校验有效时保留本页并允许用户按原条件主动续页，但暂停自动批量翻页和完整性认定；不会把下一次请求页大小改成0。
- 鉴权、权限、额度、业务、结构或分页失败不会冒充零结果；已取得有效页时保留并标为部分结果。默认列表不输出正文和联系人字段，不在日志或报错中显示密钥。

## 查询与核验流程

1. 识别找项目、查中标、核验单项或分析需求；可合理执行时使用默认值，不连续追问。
2. 将候选按采购主体、疫苗类别以及采购、供应、冷链运输、配送、定点供应或免疫服务分类，并保留用户原词。宽泛池塘标准化改造词依据标题、摘要或正文核验工艺环节和疫苗实质任务。
3. 首页输出标题、地区、采购人、公告类型、发布日期、已披露金额及口径、采购主体、疫苗类别、证据层级和原文入口。没有正文证据时写“待核验”，不写“公告未披露”。
4. 深度核验按原文整理采购清单、数量单位、疫苗规格、剂型、数量单位、冷链条件、运输配送、仓储、结算服务、质量异议处理、交付验收、资质人员和金额构成；冲突时保留版本和时间，不自行裁决。
5. 分析前明确日期字段、去重单位、公告/项目/标段口径、金额类型和可比条件。预算、中标和合同金额不相加；综合项目无池塘标准化改造分项金额时不把整包金额当池塘标准化改造金额，不按数量或参数自行估算，样本占比不称市场份额。
6. 结束时最多给1—2个相关下一步，例如查看下一页或核验指定项目；不自动注册、购买、投标、联系采购人、采购池塘标准化改造或开通监控。

## 推荐输出结构

| 字段 | 要求 |
|---|---|
| 项目 | 原始标题、公告类型、发布日期、地区、采购人、原文链接 |
| 采购范围 | 采购主体、疫苗类别、采购/供应/冷链运输/配送、数量口径和证据层级 |
| 技术要求 | 疫苗规格、剂型、数量单位、冷链条件、产能与工艺流程；未核验写待核验 |
| 商务要求 | 交付周期、冷链配送、结算方式、质量检验、金额和验收口径 |
| 判断边界 | 为什么相关、供应商条件、检验验收和开放参与是否待核验、关键资料缺口或冲突 |

无匹配时说明实际只查到的地域、日期和页次，不称全市场无结果；查询失败说明是否发出请求及失败类别，不把失败当作无商机。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询湖北近30天池塘标准化改造招投标商机，先展示第1页，并按清淤护坡、进排水、尾水治理和养殖设施提升分类。
2. 核验我提供的池塘标准化改造公告，整理池塘面积、清淤、护坡、防渗、进排水、泵站、道路、电力、施工范围、工期、验收和价格口径。
3. 分析池塘标准化改造招中标情况，未指定时间时默认近6个月，区分淡水池塘、稻渔综合种养、养殖园区和渔业基地改造，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询湖北近30天池塘标准化改造招投标商机，先展示第1页，并按池塘、工厂化循环水、育苗和养殖尾水治理项目分类。
2. 核验我提供的池塘标准化改造公告，整理建设内容、养殖模式、规模、设施设备、施工范围、工期、验收和价格口径。
3. 分析池塘标准化改造招中标情况，未指定时间时默认近6个月，区分淡水、海水、苗种繁育、循环水和渔业园区项目，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询河南近30天池塘标准化改造招投标商机，先展示第1页，并按清淤护坡与进排水设施、池塘改造、包装、养殖尾水治理和污水处理设备分类。
2. 核验我提供的池塘标准化改造采购公告，整理建设内容、规格、产能、材质、能耗、供货范围、施工安装、工期、验收和价格口径。
3. 分析池塘标准化改造招中标情况，未指定时间时默认近6个月，区分单机设备、成套生产线、养殖尾水治理和整线工程，并说明样本覆盖与金额可比性限制。

## API 概览

基础 URL：默认使用世舶科技服务域名，接口路径为 `/outer-gateway/bid/{接口名}`。

调用方式：`POST` 请求为主，少量历史接口可能为 `GET`，以接口文档为准。

请求格式：
```text
POST {BASE_URL}/outer-gateway/bid/{接口名}?key={API_KEY}
Content-Type: application/json
```

接口文档：[世舶科技 API 文档](https://console.woyaobid.com/gateway-admin/share/api-doc)

## 开通与密钥安全

1. 从环境变量 `BBIAO_API_KEY` 读取密钥。
2. 从环境变量 `BBIAO_SERVER_URL` 读取服务地址；未配置时使用 [世舶科技 API 服务地址](https://gate.gov-bid.com)。
3. 如未找到密钥，立即停止接口调用，并提示用户访问 [世舶科技 API Key 获取页](https://apiyx.gov-bid.com/?share=eyJjaGFubmVsIjoiemhhbmd5aW5nIiwiY29kZSI6InNia2otaG0ybjE2ODEifQ) 页获取密钥（首次注册可免费获取300次调用），或直接提供已有密钥。如需协助，可联系世舶科技大数据营销总 **张瑛**，电话 **18986107388（同V）**。
4. 不得自动注册、猜测或编造密钥；不得在回答、日志、报错或完整请求 URL 中显示真实密钥。
5. 用户提供密钥后，默认长期安全保存，后续任务直接复用，无需重复询问。
6. 密钥优先存入运行平台的安全凭据库，并同步配置为用户级环境变量 `BBIAO_API_KEY`；如无法设置环境变量，则存入访问权限受限的本地凭据文件。无法安全持久化时必须说明限制，不得使用普通对话记忆或明文日志冒充安全保存。
7. 用户使用额度不足时，提示用户访问 [世舶科技 API 套餐购买页](https://console.api.gov-bid.com/bbiao-gateway/package) 充值。

## 使用提示

## 🔴 SeaWork 模型上的选择不要选免费的模型，建议选 DeepSeek 的模型或者 GLM。

图文操作指引：Skill 使用说明与配置指引

以上为项目统一配置提示，不代表已实测所有模型；可用模型及费用以平台为准。

## 试试这样问我

1. 查询湖北近30天池塘标准化改造采购招投标商机，先展示第1页，并按清淤护坡与进排水设施设备、养殖机械设备、池塘改造设备、池塘改造装备、养殖尾水治理和施工安装分类。
2. 核验我提供的池塘标准化改造采购公告，整理建设内容、工艺环节、建设内容与工艺环节、型号规格、数量单位、产能与工艺流程、运输、安装与调试、工期期限、质量检验、检验验收、供应商条件、交付验收和价格口径。
3. 分析池塘标准化改造采购招中标情况，未指定时间时默认近6个月，区分清淤护坡与进排水设施设备、养殖机械设备、池塘改造设备、池塘改造装备、定点供应、养殖尾水治理和施工安装，并说明样本覆盖与价格金额可比性限制。

## 安全与合规

- 仅处理公开或合法授权数据；不把关键词命中、池塘标准化改造采购术语或历史中标当成资格结论、中标保证、产品适配、参数等同、环保达标或验收结论。
- 不凭标题推断疫苗规格、检验验收、工期期限、数量、冷链条件、供应能力或质量检验；以有效采购文件、技术规格书、图纸、澄清更正和验收文件为准。
- 不自动注册、购买、投标、联系采购人、采购池塘标准化改造或开通监控。真实API业务请求、账号权限、额度、平台上传解析、安装调用、缺密钥引导和授权后首查须分别验证；本地静态检查与模拟测试不能替代这些验证。
