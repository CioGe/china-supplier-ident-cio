# multilingual-glossary.md — 多语种映射与检索用词（中文主检索）

配合 SKILL.md 第 1、3、7 节使用。本文件只负责"语言选择 + 用词统一"，不改变任何评估口径。

**语言三层分离（硬性）**：
1. 用户说什么语言，就用什么语言回答；提问、确认、摘要用用户语言。
2. 检索以**中文**查中国境内信息源为主——本 skill 查的是中国供应商，中文关键词才有价值；⛔ 不因用户说外语而改用外语查中国供应商。
3. 英语 / 其他语种仅用于查境外信息源作辅助；报告最后翻译成用户语言生成。
4. 因此：本文件第 1 节管"回答与报告语言"，第 2 节管"检索语言"，两者相互独立。

## 1. 语言代码与模板映射（17 种，= 用户语言 = 报告语言）

| 用户语言 | 代码 | 模板文件（`references/` 下） | `html lang` | 方向 |
| --- | --- | --- | --- | --- |
| 简体中文 | zh-CN | `report-template.html` | zh-CN | LTR |
| English | en | `report-template-en.html` | en | LTR |
| Deutsch 德语 | de | `report-template-de.html` | de | LTR |
| Italiano 意大利语 | it | `report-template-it.html` | it | LTR |
| Nederlands 荷兰语 | nl | `report-template-nl.html` | nl | LTR |
| Svenska 瑞典语 | sv | `report-template-sv.html` | sv | LTR |
| Español 西班牙语 | es | `report-template-es.html` | es | LTR |
| Français 法语 | fr | `report-template-fr.html` | fr | LTR |
| 한국어 韩语 | ko | `report-template-ko.html` | ko | LTR |
| 日本語 日语 | ja | `report-template-ja.html` | ja | LTR |
| العربية 阿拉伯语 | ar | `report-template-ar.html` | ar | **RTL** |
| Русский 俄语 | ru | `report-template-ru.html` | ru | LTR |
| Português 葡萄牙语 | pt | `report-template-pt.html` | pt-PT | LTR |
| ไทย 泰语 | th | `report-template-th.html` | th | LTR |
| Tiếng Việt 越南语 | vi | `report-template-vi.html` | vi | LTR |
| Bahasa Melayu 马来语 | ms | `report-template-ms.html` | ms | LTR |
| 繁體中文 | zh-Hant | `report-template-zh-Hant.html` | zh-Hant | LTR |

判定顺序：① 用户最近一条指令的语言优先；② 会话主体语言次之；③ 中英夹杂时按最后指令；④ 不在表内 → 用英文模板并注明限制。模板正文为对应语言，模板内英文 HTML 注释仅给 AI 看的填充说明，不进入交付内容。
⛔ 此处的"语言"只决定**回答与报告**的语言，不决定检索语言；检索语言见第 2 节，始终以中文为主。

- 葡萄牙语模板为**欧洲葡语（pt-PT）**；面向巴西市场时可把"secção / utilizador / contacto / dados"替换为"seção / usuário / contato / dados"，其余结构不变。
- 阿拉伯语模板已内置 `dir="rtl"` 与镜像 CSS；报告中的数字、URL、证书编号、HS 编码保持 LTR，不要加 RTL 标记。
- 所有模板的 27 个 `{{占位符}}` 完全一致，替换规则不变。

## 2. 检索词根（中文主检索 + 境外语种辅助）

**用法分主次，⚠ 与用户语言无关**：
- **主检索（必做）= 表中 `zh-CN` 一行**：用中文词根 + 公司中文全称 / 中文别名 + 中文产品名，代入 `search-playbook.md` 第 3 节模板，查中国信息源（企查查、天眼查、信用中国、裁判文书网、巨潮、国内行业媒体、1688、阿里国际、中国制造网等）。无论用户用德语、日语还是阿拉伯语提问，这一步都必须用中文执行。
- **辅助检索（按需）= 其他语种行**：仅当要查境外信息源（EU Safety Gate、CPSC、NHTSA、FCC ID、UL、平台海外站、境外行业媒体）时，用对应语种或英语词根，例如德语 `<产品> Rückruf`、英语 `<产品> recall`。这是补充，⛔ 不得替代中文主检索。
- 境外辅助结果用来补合规通报、证书状态与标杆数据；中文源与境外源冲突时并列标"口径冲突，待核实"，⛔ 不得用境外来源直接否定未验证的中文信息。
- 来源标题保留原文，不翻译成中文或用户语言。

| 代码 | 供应商 | 认证 | 工厂 | 出口 | 召回 / 投诉 | 质量 |
| --- | --- | --- | --- | --- | --- | --- |
| **zh-CN（主检索）** | **供应商** | **认证** | **工厂** | **出口** | **召回 / 投诉** | **质量** |
| en | supplier | certification | factory | export | recall / complaint | quality |
| de | Lieferant | Zertifizierung | Werk / Fabrik | Export | Rückruf / Beschwerde | Qualität |
| it | fornitore | certificazione | stabilimento | esportazione | richiamo / reclamo | qualità |
| nl | leverancier | certificering | fabriek | export | terugroepactie / klacht | kwaliteit |
| sv | leverantör | certifiering | fabrik | export | återkallelse / klagomål | kvalitet |
| es | proveedor | certificación | fábrica | exportación | retirada / queja | calidad |
| fr | fournisseur | certification | usine | exportation | rappel / réclamation | qualité |
| ko | 공급업체 | 인증 | 공장 | 수출 | 리콜 / 불만 | 품질 |
| ja | サプライヤー | 認証 | 工場 | 輸出 | リコール / クレーム | 品質 |
| ar | مورد | شهادة | مصنع | تصدير | استدعاء / شكوى | جودة |
| ru | поставщик | сертификат | завод | экспорт | отзыв / жалоба | качество |
| pt | fornecedor | certificação | fábrica | exportação | recolha / reclamação | qualidade |
| th | ผู้จำหน่าย | ใบรับรอง | โรงงาน | ส่งออก | เรียกคืน / ข้อร้องเรียน | คุณภาพ |
| vi | nhà cung cấp | chứng nhận | nhà máy | xuất khẩu | thu hồi / khiếu nại | chất lượng |
| ms | pembekal | pensijilan | kilang | eksport | penarikan balik / aduan | kualiti |
| zh-Hant | 供應商 | 認證 | 工廠 | 出口 | 召回 / 投訴 | 品質 |

## 3. 风险等级与核实徽章用词（报告内统一）

| 代码 | 高 / 中 / 低 | 属实 / 部分一致 / 存疑 / 无法核实 |
| --- | --- | --- |
| zh-CN | 高 / 中 / 低 | 属实 / 部分一致 / 存疑 / 无法核实 |
| en | High / Medium / Low | Confirmed / Partially consistent / Contradicted / Unverified |
| de | Hoch / Mittel / Niedrig | Bestätigt / Teilweise übereinstimmend / Widersprüchlich / Nicht verifizierbar |
| it | Alto / Medio / Basso | Confermato / Parzialmente coerente / Contraddittorio / Non verificabile |
| nl | Hoog / Gemiddeld / Laag | Bevestigd / Gedeeltelijk overeenkomend / Tegenstrijdig / Niet verifieerbaar |
| sv | Hög / Medel / Låg | Bekräftad / Delvis överensstämmande / Motstridig / Ej verifierbar |
| es | Alto / Medio / Bajo | Confirmado / Parcialmente coherente / Contradictorio / No verificable |
| fr | Élevé / Moyen / Faible | Confirmé / Partiellement cohérent / Contradictoire / Non vérifiable |
| ko | 높음 / 보통 / 낮음 | 확인됨 / 부분 일치 / 모순 / 검증 불가 |
| ja | 高 / 中 / 低 | 確認済み / 部分一致 / 矛盾 / 検証不可 |
| ar | مرتفع / متوسط / منخفض | مؤكَّد / متوافق جزئيًا / متناقض / غير قابل للتحقق |
| ru | Высокий / Средний / Низкий | Подтверждено / Частично совпадает / Противоречит / Не проверено |
| pt | Alto / Médio / Baixo | Confirmado / Parcialmente coerente / Contraditório / Não verificável |
| th | สูง / กลาง / ต่ำ | ยืนยันแล้ว / สอดคล้องบางส่วน / ขัดแย้ง / ตรวจสอบไม่ได้ |
| vi | Cao / Trung bình / Thấp | Đã xác nhận / Phần nhất quán / Mâu thuẫn / Không xác minh được |
| ms | Tinggi / Sederhana / Rendah | Disahkan / Separa konsisten / Bercanggah / Tidak dapat disahkan |
| zh-Hant | 高 / 中 / 低 | 屬實 / 部分一致 / 存疑 / 無法核實 |

徽章颜色类名不变（`ok` / `warn` / `bad`），只替换徽章文字。

## 4. 质量约束

- 上表译文为界面用词，用于报告结构与提问；事实、数字、证书编号、来源标题、公司名保持原文，不翻译。
- 非英语模板由英文模板统一生成，术语一致性已校验。阿拉伯语、泰语、越南语等小语种建议由目标市场同事做一次母语校对后再对外发送；校对只改文案，不改结构与占位符。
- 报告中"待核实 / 未查到"也必须本地化，不得留中文或英文混入（专有名词与来源标题除外）。
