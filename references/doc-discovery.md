# doc-discovery.md — 介绍文档发现与解析（china-supplier-ident-cio）

配合 SKILL.md 第 2 节使用。命令给出 Windows PowerShell 5.1+ 与 POSIX shell（bash / zsh）两套，按宿主机器选择；平台差异与降级见 `agent-compat.md` 第 4 节。
原则：**用户无感、自动执行、可降级、不中断主流程**。文档内容仅本地分析，⛔ 不得上传或写入任何外部服务。
若宿主智能体无法执行命令：跳过本节，直接询问用户是否提供介绍文档，不中断主流程。

## 1. 文档发现（按文件名匹配供应商名）

输入：供应商名称 + 常用别名数组（中文 / 英文 / 拼音 / 缩写）。
输出：候选文档列表（最可能的排最前）。
注：PowerShell 5.1 读取 .ps1 文件默认按 GBK，如粘贴中文别名出现乱码，改用英文 / 拼音别名，或把别名写成 Unicode 转义。

```powershell
# 1) 名称别名（按本次供应商补充；含全称关键词与常用简称）
$names = @('深圳市某某精密', 'Shenzhen XXX Precision', 'XXX Precision')

# 2) 检索范围：当前工作目录 + 个人常用目录（含 OneDrive 同步副本）；⛔ 不做全盘扫描
$roots = @(
  (Get-Location).Path,
  "$env:USERPROFILE\Desktop",
  "$env:USERPROFILE\Documents",
  "$env:USERPROFILE\Downloads",
  "$env:USERPROFILE\OneDrive\Desktop",
  "$env:USERPROFILE\OneDrive\Documents",
  "$env:USERPROFILE\OneDrive\Downloads"
) | Where-Object { $_ -and (Test-Path -LiteralPath $_) } | Select-Object -Unique

# 3) 允许的扩展名
$exts = @('.pdf', '.ppt', '.pptx', '.doc', '.docx', '.xls', '.xlsx', '.txt', '.md', '.html', '.htm')

# 4) 遍历（深度 <= 3 层）+ 文件名（不含扩展名）包含任一别名
$cands = foreach ($r in $roots) {
  Get-ChildItem -Path $r -Recurse -Depth 3 -File -ErrorAction SilentlyContinue |
    Where-Object { $exts -contains $_.Extension.ToLower() } |
    Where-Object { $names | Where-Object { $_ -and ($_.BaseName -like "*$_*") } } |
    ForEach-Object {
      $pos = [int]::MaxValue
      foreach ($n in $names) {
        if ($n -and ($_.BaseName -like "*$n*")) {
          $i = $_.BaseName.IndexOf($n)
          if ($i -ge 0 -and $i -lt $pos) { $pos = $i }
        }
      }
      [pscustomobject]@{ Path = $_.FullName; Size = $_.Length; Mtime = $_.LastWriteTime; Pos = $pos }
    }
}

# 5) 排序：别名命中位置靠前 -> 最近修改 -> 体积大
$cands | Sort-Object Pos, @{Expression='Mtime';Descending=$true}, @{Expression='Size';Descending=$true} |
  Select-Object Pos, Mtime, Size, Path | Format-Table -AutoSize
```

POSIX shell（macOS / Linux）等价实现：

```bash
# 1) 别名（按本次供应商补充）
names=("深圳市某某精密" "Shenzhen XXX Precision" "XXX Precision")
# 2) 检索范围：当前目录 + 用户常用目录；不做全盘扫描
roots=("$PWD" "$HOME/Desktop" "$HOME/Documents" "$HOME/Downloads")
# 3) 深度 <= 3 层，文件名包含任一别名
find "${roots[@]}" -maxdepth 3 -type f \( \
  -iname '*.pdf' -o -iname '*.ppt' -o -iname '*.pptx' -o -iname '*.doc' \
  -o -iname '*.docx' -o -iname '*.xls' -o -iname '*.xlsx' -o -iname '*.txt' \
  -o -iname '*.md' -o -iname '*.html' -o -iname '*.htm' \) 2>/dev/null |
while IFS= read -r f; do
  base=$(basename "$f")
  for n in "${names[@]}"; do
    case "$base" in *"$n"*) printf '%s\t%s\n' "$f" "$(date -r "$f" +%s)"; break;; esac
  done
done | sort -t $'\t' -k2,2nr | head -10
# 解析：docx/pptx/xlsx 用 unzip -p <file> word/document.xml 等抽 XML 文本；
#       PDF 用 pdftotext -enc UTF-8；纯文本/html 直接 cat 后去标签。
```

判定：
- **0 命中**：记录"未提供 / 未发现介绍文档"，SKILL.md 第 2 节其余步骤跳过，主流程继续。
- **1 命中**：直接使用，并在流程中告知用户文档路径（一句话，不展开）。
- **多个命中**：取排序前 1–3 份，问用户哪份是本次供应商的介绍文档（或用户确认"都用 / 都不用"）。

## 2. 文本解析（按格式分流）

解析状态分三档写入报告：**完整解析 / 部分解析 / 未解析**。

### 2.1 Office 新版（.docx / .pptx / .xlsx）— ZIP 解包抽 XML 文本

```powershell
function Get-OfficeText {
  param([string]$Path)
  $tmp = Join-Path $env:TEMP ('oe_' + [guid]::NewGuid().ToString('N'))
  New-Item -ItemType Directory -Path $tmp | Out-Null
  $zip = Join-Path $tmp 'f.zip'
  Copy-Item -LiteralPath $Path -Destination $zip -Force
  try {
    Expand-Archive -LiteralPath $zip -DestinationPath (Join-Path $tmp 'x') -Force -ErrorAction Stop
    $ext = [IO.Path]::GetExtension($Path).ToLower()
    $out = @()
    if ($ext -eq '.docx') {
      $f = Join-Path $tmp 'x\word\document.xml'
      if (Test-Path -LiteralPath $f) {
        $t = Get-Content -LiteralPath $f -Raw -Encoding UTF8
        $out += ($t -replace '</w:p>', "`n" -replace '<[^>]+>', '')
      }
    } elseif ($ext -eq '.pptx') {
      $sd = Join-Path $tmp 'x\ppt\slides'
      if (Test-Path -LiteralPath $sd) {
        Get-ChildItem -Path $sd -Filter 'slide*.xml' |
          Sort-Object { [int]([regex]::Match($_.BaseName, '(\d+)').Value) } |
          ForEach-Object {
            $t = Get-Content -LiteralPath $_.FullName -Raw -Encoding UTF8
            $out += ('--- ' + $_.BaseName + ' ---')
            $out += ($t -replace '</a:p>', "`n" -replace '<[^>]+>', '')
          }
      }
    } elseif ($ext -eq '.xlsx') {
      $f = Join-Path $tmp 'x\xl\sharedStrings.xml'
      if (Test-Path -LiteralPath $f) {
        $t = Get-Content -LiteralPath $f -Raw -Encoding UTF8
        $out += ($t -replace '</si>', "`n" -replace '<[^>]+>', '')
      }
    }
    ($out -join "`n").Trim()
  } catch { return $null }
  finally { Remove-Item -LiteralPath $tmp -Recurse -Force -ErrorAction SilentlyContinue }
}

$text = Get-OfficeText 'C:\path\to\intro.pptx'
```

### 2.2 纯文本（.txt / .md）与 .html

```powershell
$t = Get-Content -LiteralPath $path -Raw -Encoding UTF8
if ($path -like '*.html' -or $path -like '*.htm') {
  $t = $t -replace '(?is)<(script|style)[^>]*>.*?</\1>', '' -replace '<[^>]+>', ' '
}
```

### 2.3 PDF（三级降级）

```powershell
function Get-PdfText {
  param([string]$Path)
  # 1) pdftotext（Poppler，若已安装）
  if (Get-Command pdftotext -ErrorAction SilentlyContinue) {
    $out = [IO.Path]::ChangeExtension($Path, '.txt')
    & pdftotext -enc UTF-8 $Path $out 2>$null
    if (Test-Path -LiteralPath $out) {
      $r = Get-Content -LiteralPath $out -Raw
      Remove-Item -LiteralPath $out -ErrorAction SilentlyContinue
      if ($r.Trim()) { return $r }
    }
  }
  # 2) python + pypdf / PyPDF2（若已安装）
  if (Get-Command python -ErrorAction SilentlyContinue) {
    $code = @"
import sys
try:
    from pypdf import PdfReader
except Exception:
    from PyPDF2 import PdfReader
r = PdfReader(r'$Path')
sys.stdout.write('\n'.join((p.extract_text() or '') for p in r.pages))
"@
    $r = & python -c $code 2>$null
    if ($r -and (($r -join '') -match '\S')) { return ($r -join "`n") }
  }
  # 3) 兜底：二进制抓连续可打印片段（仅对未压缩 / 简单 PDF 有效）
  $bytes = [IO.File]::ReadAllBytes($Path)
  $txt = [Text.Encoding]::UTF8.GetString($bytes)
  $frag = [regex]::Matches($txt, '[\u4e00-\u9fff A-Za-z0-9 ,.;:%/\-()（）]{6,}') | ForEach-Object { $_.Value }
  if ($frag.Count -gt 5) { return ($frag -join "`n") }
  return $null
}

$pdftext = Get-PdfText 'C:\path\to\intro.pdf'
if (-not $pdftext) {
  # 标记"PDF 未解析"：问用户一次（粘贴关键页 / 提供 PPT 或 DOCX 版本 / 跳过）；
  # 用户不提供则跳过文档核实，主流程继续。
}
```

### 2.4 旧版二进制（.doc / .ppt / .xls）

Expand-Archive 不适用。告知用户"该文档为旧版格式，无法自动解析"，问一次：转换为 docx / pptx 后重发，或跳过。用户不处理则标"未解析"，主流程继续。

## 3. 声明清单提取（跨境 10 维）

只收**事实型声明**（可被公开信息证实 / 证伪），营销性空话（"行业领先""一流团队"）不列入。按维度逐条摘录，记录"声明摘要 + 文档位置（页码 / 节标题）"：

| # | 维度 | 典型声明形态 |
| --- | --- | --- |
| 1 | 公司事实 | 全称、成立时间、注册资本、股东 / 实控人、人员规模、主体类型（工厂 / 工贸一体 / 贸易商） |
| 2 | 资质与目标市场认证 | CE / FCC / UL / ETL / RoHS / REACH / UKCA / IATF 16949 / ISO 9001 / UN 38.3 等，含证书编号、持有方、获证时间、有效期 |
| 3 | 出口履历与海外客户 | 服务过的海外客户、市场、年份、供货产品；欧盟责任人是否指定 |
| 4 | 产品与 HS 编码 | 主产品、具体型号、技术参数、HS 编码（若文档给出） |
| 5 | 工厂 / 产能 / 设备 | 工厂地点、年产能、关键设备数量、在建项目、外协比例 |
| 6 | 研发与专利 | 研发人数、专利数量、实验室 / 技术中心名称 |
| 7 | 质量体系 / 第三方验货 | ISO 9001 / IATF 16949、检验流程、第三方验货报告、客户审核记录 |
| 8 | 荣誉 / 排名 | 行业排名、客户奖项、政府荣誉（含年份） |
| 9 | 财务 / 规模 | 营收、出口额、市场份额、融资（仅当文档给出具体数字） |
| 10 | 样品与 OEM/ODM 政策 | 免费样 / 付费样 / 不支持、OEM / ODM 能力、打样周期 |

## 4. 核实与标注

- 每条声明并入 SKILL.md 第 3 节对应维度检索（公司事实 → 维度 1；认证 → 维度 3；出口客户 → 维度 2；产品 / HS → 维度 3/4；产能 → 维度 4；研发 → 维度 6；质量体系 → 维度 5；荣誉 / 财务 → 维度 1/10）。
- 核心声明（认证、出口客户、供货产品、产能）**至少两条独立检索路径**尝试核实。
- 结论四档（报告徽章）：
  - **属实**（badge ok）：独立公开来源与声明一致，注明来源编号。
  - **部分一致**（badge warn）：部分细节不符（年份 / 数字 / 范围 / 型号），并列两种口径。
  - **存疑**（badge bad）：与公开信息矛盾，写明矛盾点。
  - **无法核实**（badge warn）：无公开渠道可查，标注"仅供应商自称"。
- 文档中引用的法规 / 税率一律标"文档口径"，不作现行结论；按 `search-playbook.md` 第 6 节复核。

## 5. 产品推断与用户确认

- 输入：文档第 4 维度（产品 / HS）+ 用户已答的 Q2 品类 / Q3 目标市场 / Q4 应用场景。
- 推断 1–3 个最可能的考察产品（文档强调 × 目标市场合规清单匹配度 × 应用场景）。
- 与用户确认："介绍文档重点介绍了 A / B / C 类产品，结合目标市场【X】与应用场景【Y】，判断本次考察产品最可能是【Z】。是否就【Z】展开调查？"
- 确认后的产品驱动：Q2 答案细化、第 3 节检索重点、第 4 节证据源映射（`search-playbook.md` 第 4 节）、G3 门槛清单。
- 文档与用户口径冲突时：以用户为准，文档侧在报告标注"与用户提供口径不一致"。

## 6. 报告引用格式

- 信息来源节：`[n] 供应商介绍文档《<文件名>》（本地文件：<相对路径或盘符路径>，<格式>，解析状态：完整 / 部分 / 未解析）— 非网络来源（<访问日期>）`。
- 报告正文"介绍文档核实"节：四列表（文档声明 / 文档位置 / 核实结果 / 公开佐证与说明），核实结果用徽章；表后一行产品确认结论。
