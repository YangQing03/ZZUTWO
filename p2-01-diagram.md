# 科研示意图生成与编辑
> 玻尔高校挑战赛 · 郑大分站赛 · 第二期（科研绘图与学术PPT）Skill 作品

## SKILL.md
```markdown
---
name: scientific-diagram
description: 从科研材料提取实体与关系，生成可编辑 SVG 示意图并渲染预览，保留证据映射。用于装置图、结构关系图、流程图、概念示意图。
---

# 科研示意图生成与编辑

## 适用场景
装置、结构、关系、流程类示意图。重点是实体关系正确、层级与箭头方向对、图例与数据一致。

## 工作流（严格顺序）
1. **读输入**：读 `/input/case.json` 与 `task.md`，再读实际材料文件（PDF/JSON/数据表），不凭文件名或标签臆测内容。
2. **抽取**：从材料中抽取实体（nodes：id/label/kind/evidence）与关系（edges：from/to/label/kind/evidence），标注方向（激活/抑制/包含/上下游/时序）。
3. **写结构化 JSON** 到 `/app/work/figure.json`，字段：`title`、`nodes[]`（id/label/kind/evidence）、`edges[]`（from/to/label/kind/evidence）、`legend`。
4. **生成可编辑 SVG**：
   ```bash
   python3 scripts/build_svg.py --fig /app/work/figure.json --out /app/output/figure.svg
   ```
5. **渲染预览**：
   ```bash
   python3 scripts/render.py --input /app/output/figure.svg --outdir /app/output
   ```
6. **写 result.json**：`case_id` + 全部 output_contract 字段 + `status`（success/partial/failed）+ `evidence_map` + `uncertainty` + `change_log`。可编辑源文件与预览放 `/app/output/`。
7. **自检**：
   ```bash
   python3 scripts/check_artifacts.py --output_dir /app/output --source_json /app/work/figure.json --out /app/work/check.json
   ```
   修复所有 `evidence_gaps`（每个节点/边都要有 evidence）。

## 硬性规则
- 每个节点/边必须带 `evidence`（材料中的位置），不得画材料中不存在的实体、关系、数值或单位。
- 必须同时交付**可编辑 SVG（文字可选、图层可改）+ 渲染 PNG/PDF 预览**，不能只给位图或占位图。
- 图例、颜色映射、坐标与所依据的数据逐项一致；箭头方向与层级表达正确（激活≠抑制、上下游不颠倒）。
- 材料缺失/冲突/需人工确认处，`status=partial` 并写入 `uncertainty`；运行失败保存部分产物并说明，不伪造结果。

## 输出契约
`result.json` 必含：`case_id`、`status`、`figure.svg, figure.png, evidence_map`、`uncertainty`、`change_log`。
可编辑源文件（`figure.svg`）与渲染预览（`figure.png`/`figure.pdf`）放 `/app/output/`。

## 异常处理
材料无实体可抽 → 产出最小骨架图并 `status=partial`；渲染失败 → 仍交 SVG 源文件并在 `uncertainty` 说明；脚本报错 → 读 stderr 修复后重跑，不静默跳过。
```

## scripts/build_svg.py
```python
#!/usr/bin/env python3
"""Build an editable SVG diagram from a structured figure JSON (deterministic).

Input JSON:
{
  "title": "...",
  "nodes": [ {"id","label","kind","x"?, "y"?, "evidence"?} ],
  "edges": [ {"from","to","label"?, "kind"?, "evidence"?} ],
  "legend": { "kind": "label", ... },     # optional
  "width": 960, "height": 540             # optional
}

No model calls. Auto-layouts a grid when x/y are absent. Output is a text SVG
with selectable text, arrowheads for directed edges, and a legend box.
"""

from __future__ import annotations

import argparse
import json
import math
import sys
from pathlib import Path

_KIND_COLORS = {
    "entity": "#e8f0fe", "process": "#fef7e0", "data": "#e6f4ea",
    "result": "#fce8e6", "structure": "#f3e8fd", "relation": "#ffffff",
    "default": "#f1f3f4",
}
_EDGE_COLORS = {"activates": "#d93025", "inhibits": "#188038",
                "produces": "#1a73e8", "default": "#5f6368"}


def _layout(nodes, width, height):
    n = len(nodes)
    if n == 0:
        return
    cols = max(1, math.ceil(math.sqrt(n)))
    rows = math.ceil(n / cols)
    cw = width / (cols + 1)
    ch = height / (rows + 1)
    for i, nd in enumerate(nodes):
        if "x" not in nd or nd["x"] is None:
            nd["x"] = cw * (i % cols + 1)
        if "y" not in nd or nd["y"] is None:
            nd["y"] = ch * (i // cols + 1)


def build_svg(fig):
    width = int(fig.get("width", 960))
    height = int(fig.get("height", 540))
    nodes = fig.get("nodes", [])
    edges = fig.get("edges", [])
    legend = fig.get("legend") or {}
    title = fig.get("title", "")
    _layout(nodes, width, height)

    pos = {}
    for nd in nodes:
        pos[nd["id"]] = (float(nd["x"]), float(nd["y"]))
    node_w, node_h = 150, 52

    parts = [
        '<?xml version="1.0" encoding="UTF-8"?>',
        f'<svg xmlns="http://www.w3.org/2000/svg" width="{width}" height="{height}" '
        f'viewBox="0 0 {width} {height}">',
        '  <defs>',
        '    <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5" '
        'markerWidth="6" markerHeight="6" orient="auto-start-reverse">',
        '      <path d="M 0 0 L 10 5 L 0 10 z" fill="#5f6368"/>',
        '    </marker>',
        '  </defs>',
        f'  <text x="{width/2}" y="28" text-anchor="middle" '
        f'font-size="20" font-family="sans-serif">{_esc(title)}</text>',
    ]

    # edges (draw before nodes so nodes sit on top)
    for e in edges:
        a, b = pos.get(e["from"]), pos.get(e["to"])
        if not a or not b:
            continue
        col = _EDGE_COLORS.get(str(e.get("kind")), _EDGE_COLORS["default"])
        x1, y1 = a[0], a[1] + node_h / 2
        x2, y2 = b[0], b[1] - node_h / 2
        parts.append(f'  <line x1="{x1:.1f}" y1="{y1:.1f}" x2="{x2:.1f}" '
                     f'y2="{y2:.1f}" stroke="{col}" stroke-width="2" '
                     f'marker-end="url(#arrow)"/>')
        if e.get("label"):
            parts.append(f'  <text x="{(x1+x2)/2:.1f}" y="{(y1+y2)/2-4:.1f}" '
                         f'text-anchor="middle" font-size="11" '
                         f'font-family="sans-serif" fill="{col}">{_esc(e["label"])}</text>')

    # nodes
    for nd in nodes:
        x, y = pos[nd["id"]]
        fill = _KIND_COLORS.get(str(nd.get("kind")), _KIND_COLORS["default"])
        parts.append(f'  <rect x="{x-node_w/2:.1f}" y="{y-node_h/2:.1f}" '
                     f'width="{node_w}" height="{node_h}" rx="8" fill="{fill}" '
                     f'stroke="#3c4043" stroke-width="1.5"/>')
        parts.append(f'  <text x="{x:.1f}" y="{y:.1f}" text-anchor="middle" '
                     f'dominant-baseline="middle" font-size="13" '
                     f'font-family="sans-serif">{_esc(nd["label"])}</text>')

    # legend
    if legend:
        lx, ly = 12, height - 14
        for i, (k, lab) in enumerate(legend.items()):
            fill = _KIND_COLORS.get(k, _KIND_COLORS["default"])
            bx = lx + i * 150
            parts.append(f'  <rect x="{bx}" y="{ly-12}" width="14" height="14" '
                         f'rx="3" fill="{fill}" stroke="#3c4043"/>')
            parts.append(f'  <text x="{bx+20}" y="{ly}" font-size="12" '
                         f'font-family="sans-serif">{_esc(lab)}</text>')

    parts.append('</svg>')
    return "\n".join(parts) + "\n"


def _esc(s):
    return (str(s).replace("&", "&amp;").replace("<", "&lt;")
            .replace(">", "&gt;"))


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--fig", required=True)
    ap.add_argument("--out", required=True)
    args = ap.parse_args()
    fig = json.loads(Path(args.fig).read_text(encoding="utf-8"))
    svg = build_svg(fig)
    Path(args.out).parent.mkdir(parents=True, exist_ok=True)
    Path(args.out).write_text(svg, encoding="utf-8")
    print(json.dumps({"svg": str(Path(args.out)), "nodes": len(fig.get("nodes", [])),
                      "edges": len(fig.get("edges", []))}, ensure_ascii=False))


if __name__ == "__main__":
    main()
```

## scripts/build_pptx.py
```python
#!/usr/bin/env python3
"""Build an editable PPTX deck from a structured slide JSON (deterministic).

Input JSON:
{
  "title": "...",
  "slides": [
    {"title": "...", "bullets": ["..."], "notes": "...",
     "evidence": ["paper §2.1 / Table 1"]}
  ]
}

Uses python-pptx if available; otherwise writes a minimal valid PPTX via
stdlib zipfile (text-only slides). Output always ends with speaker notes on
every slide.
"""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path


def _minimal_pptx(deck, out):
    """Fallback: build a minimal but valid PPTX with stdlib only."""
    import zipfile

    def slide_xml(i, s):
        title = _esc(s.get("title", f"Slide {i+1}"))
        bullets = s.get("bullets", [])
        body = "".join(
            f'<a:p><a:r><a:t>{_esc(b)}</a:t></a:r></a:p>' for b in bullets)
        notes = _esc(s.get("notes", ""))
        return (
            '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>'
            '<p:sld xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" '
            'xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships" '
            'xmlns:p="http://schemas.openxmlformats.org/presentationml/2006/main">'
            '<p:cSld><p:spTree><p:nvGrpSpPr><p:cNvPr id="1" name=""/><p:cNvGrpSpPr/>'
            '<p:nvPr/></p:nvGrpSpPr><p:grpSpPr>'
            '<a:xfrm><a:off x="0" y="0"/><a:ext cx="0" cy="0"/>'
            '<a:chOff x="0" y="0"/><a:chExt cx="0" cy="0"/></a:xfrm></p:grpSpPr>'
            f'<p:sp><p:nvSpPr><p:cNvPr id="2" name="Title"/><p:cNvSpPr/>'
            '<p:nvPr><p:ph type="title"/></p:nvPr></p:nvSpPr>'
            '<p:spPr/><p:txBody><a:bodyPr/><a:lstStyle/>'
            f'<a:p><a:r><a:t>{title}</a:t></a:r></a:p>'
            '</p:txBody></p:sp>'
            f'<p:sp><p:nvSpPr><p:cNvPr id="3" name="Body"/><p:cNvSpPr/>'
            '<p:nvPr><p:ph type="body" idx="1"/></p:nvPr></p:nvSpPr>'
            '<p:spPr/><p:txBody><a:bodyPr/><a:lstStyle/>'
            f'{body}</p:txBody></p:sp>'
            '</p:spTree></p:cSld>'
            f'<p:clrMapOvr><a:overrideClrMapping bg1="lt1" tx1="dk1" bg2="lt2" '
            'tx2="dk2" accent1="accent1" accent2="accent2" accent3="accent3" '
            'accent4="accent4" accent5="accent5" accent6="accent6" hlink="hlink" '
            'folHlink="folHlink"/></p:clrMapOvr>'
            f'<mc:AlternateContent xmlns:mc="http://schemas.openxmlformats.org/markup-compatibility/2006"/>'
            f'<p:notesSlide xmlns:p="http://schemas.openxmlformats.org/presentationml/2006/main"/>'
            '</p:sld>'
        )

    with zipfile.ZipFile(out, "w", zipfile.ZIP_DEFLATED) as z:
        z.writestr("[Content_Types].xml",
                   '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>'
                   '<Types xmlns="http://schemas.openxmlformats.org/package/2006/content-types">'
                   '<Default Extension="rels" ContentType="application/vnd.openxmlformats-package.relationships+xml"/>'
                   '<Default Extension="xml" ContentType="application/xml"/>'
                   '<Override PartName="/ppt/presentation.xml" ContentType="application/vnd.openxmlformats-officedocument.presentationml.presentation.main+xml"/>'
                   '<Override PartName="/ppt/slideMasters/slideMaster1.xml" ContentType="application/vnd.openxmlformats-officedocument.presentationml.slideMaster+xml"/>'
                   '<Override PartName="/ppt/slideLayouts/slideLayout1.xml" ContentType="application/vnd.openxmlformats-officedocument.presentationml.slideLayout+xml"/>'
                   + "".join(f'<Override PartName="/ppt/slides/slide{i+1}.xml" ContentType="application/vnd.openxmlformats-officedocument.presentationml.slide+xml"/>' for i in range(len(deck.get("slides", []))))
                   + '<Override PartName="/ppt/notesSlides/notesSlide1.xml" ContentType="application/vnd.openxmlformats-officedocument.presentationml.notesSlide+xml"/>'
                   '</Types>')
        z.writestr("_rels/.rels",
                   '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>'
                   '<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">'
                   '<Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/officeDocument" Target="ppt/presentation.xml"/>'
                   '</Relationships>')
        z.writestr("ppt/presentation.xml",
                   '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>'
                   '<p:presentation xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" '
                   'xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships" '
                   'xmlns:p="http://schemas.openxmlformats.org/presentationml/2006/main">'
                   '<p:sldMasterIdLst><p:sldMasterId id="2147483648" r:id="rId1"/></p:sldMasterIdLst>'
                   '<p:sldIdLst>' + "".join(f'<p:sldId id="{256+i}" r:id="rId{i+2}"/>' for i in range(len(deck.get("slides", [])))) + '</p:sldIdLst>'
                   '<p:sldSz cx="12192000" cy="6858000"/>'
                   '</p:presentation>')
        z.writestr("ppt/_rels/presentation.xml.rels",
                   '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>'
                   '<Relationships xmlns="http://schemas.openxmlformats.org/package/2006/relationships">'
                   '<Relationship Id="rId1" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/slideMaster" Target="slideMasters/slideMaster1.xml"/>'
                   + "".join(f'<Relationship Id="rId{i+2}" Type="http://schemas.openxmlformats.org/officeDocument/2006/relationships/slide" Target="slides/slide{i+1}.xml"/>' for i in range(len(deck.get("slides", []))))
                   + '</Relationships>')
        z.writestr("ppt/slideMasters/slideMaster1.xml",
                   '<?xml version="1.0" encoding="UTF-8" standalone="yes"?>'
                   '<p:sldMaster xmlns:a="http://schemas.openxmlformats.org/drawingml/2006/main" '
                   'xmlns:r="http://schemas.openxmlformats.org/officeDocument/2006/relationships" '
                   'xmlns:p="http://schemas.openxmlformats.org/presentationml/2006/main"/>')
        for i, s in enumerate(deck.get("slides", [])):
            z.writestr(f"ppt/slides/slide{i+1}.xml", slide_xml(i, s))


def _esc(s):
    return (str(s).replace("&", "&amp;").replace("<", "&lt;").replace(">", "&gt;"))


def build_pptx(deck, out):
    try:
        from pptx import Presentation
        from pptx.util import Inches, Pt
    except ImportError:
        _minimal_pptx(deck, out)
        return False

    prs = Presentation()
    prs.slide_width = Inches(13.333)
    prs.slide_height = Inches(7.5)

    title_slide = prs.slides.add_slide(prs.slide_layouts[0])
    title_slide.shapes.title.text = deck.get("title", "")
    if len(prs.slides) and prs.slides[0].placeholders:
        pass

    for s in deck.get("slides", []):
        sl = prs.slides.add_slide(prs.slide_layouts[1])
        sl.shapes.title.text = s.get("title", "")
        body = sl.placeholders[1].text_frame
        body.clear()
        for i, b in enumerate(s.get("bullets", [])):
            para = body.paragraphs[0] if i == 0 else body.add_paragraph()
            para.text = b
            para.level = 0
        notes = s.get("notes", "")
        if notes:
            sl.notes_slide.notes_text_frame.text = notes

    prs.save(out)
    return True


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--deck", required=True)
    ap.add_argument("--out", required=True)
    args = ap.parse_args()
    deck = json.loads(Path(args.deck).read_text(encoding="utf-8"))
    used_pptx = build_pptx(deck, args.out)
    print(json.dumps({"pptx": str(Path(args.out)),
                      "slides": len(deck.get("slides", [])),
                      "backend": "python-pptx" if used_pptx else "stdlib"},
                     ensure_ascii=False))


if __name__ == "__main__":
    main()
```

## scripts/render.py
```python
#!/usr/bin/env python3
"""Render SVG -> PNG/PDF and PPTX -> PDF/PNG previews (deterministic).

Backends tried in order:
  SVG:  cairosvg -> libreoffice (soffice)
  PPTX: libreoffice (soffice) headless convert to PDF

Outputs a JSON report listing which previews were produced.
"""

from __future__ import annotations

import argparse
import json
import subprocess
import sys
import tempfile
from pathlib import Path


def _soffice(src, outdir, fmt):
    cmd = ["soffice", "--headless", "--convert-to", fmt,
           "--outdir", str(outdir), str(src)]
    try:
        subprocess.run(cmd, check=True, capture_output=True, timeout=180)
        return True
    except Exception:
        return False


def render_svg(svg_path, outdir):
    png = outdir / (svg_path.stem + ".png")
    pdf = outdir / (svg_path.stem + ".pdf")
    made = []
    try:
        import cairosvg
        cairosvg.svg2png(url=str(svg_path), write_to=str(png),
                         output_width=1600)
        made.append(str(png))
    except Exception:
        if _soffice(svg_path, outdir, "png"):
            made.append(str(png))
    # PDF via cairosvg
    try:
        import cairosvg
        cairosvg.svg2pdf(url=str(svg_path), write_to=str(pdf))
        made.append(str(pdf))
    except Exception:
        if _soffice(svg_path, outdir, "pdf"):
            made.append(str(pdf))
    return made


def render_pptx(pptx_path, outdir):
    pdf = outdir / (pptx_path.stem + ".pdf")
    made = []
    if _soffice(pptx_path, outdir, "pdf"):
        made.append(str(pdf))
    return made


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--input", required=True)
    ap.add_argument("--outdir", required=True)
    args = ap.parse_args()
    src = Path(args.input).expanduser()
    outdir = Path(args.outdir).expanduser()
    outdir.mkdir(parents=True, exist_ok=True)

    if src.suffix.lower() == ".svg":
        made = render_svg(src, outdir)
    elif src.suffix.lower() == ".pptx":
        made = render_pptx(src, outdir)
    else:
        made = []

    print(json.dumps({"previews": made, "ok": len(made) > 0}, ensure_ascii=False))


if __name__ == "__main__":
    main()
```

## scripts/check_artifacts.py
```python
#!/usr/bin/env python3
"""Validate a case's output artifacts before writing result.json (deterministic).

Checks:
  1. result.json exists and has case_id + status.
  2. editable source file exists (SVG / PPTX).
  3. at least one rendered preview exists (PNG / PDF).
  4. every node/edge/slide has an evidence mapping (if a JSON is given).

Outputs a JSON report the agent can read to decide pass/fail.
"""

from __future__ import annotations

import argparse
import json
import sys
from pathlib import Path


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--output_dir", required=True)
    ap.add_argument("--source_json", default=None)  # figure/deck JSON to check evidence
    ap.add_argument("--out", required=True)
    args = ap.parse_args()

    d = Path(args.output_dir).expanduser()
    checks = {}

    result = d / "result.json"
    checks["result_json"] = result.exists()
    has_case_id = False
    if result.exists():
        try:
            r = json.loads(result.read_text(encoding="utf-8"))
            has_case_id = bool(r.get("case_id"))
            checks["status"] = r.get("status")
        except Exception:
            checks["result_json_valid"] = False
    checks["case_id"] = has_case_id

    svg = list(d.glob("*.svg"))
    pptx = list(d.glob("*.pptx"))
    checks["editable_source"] = bool(svg or pptx)

    previews = list(d.glob("*.png")) + list(d.glob("*.pdf"))
    checks["rendered_preview"] = len(previews) > 0
    checks["n_previews"] = len(previews)

    # evidence mapping
    missing_evidence = []
    if args.source_json and Path(args.source_json).exists():
        sj = json.loads(Path(args.source_json).read_text(encoding="utf-8"))
        for nd in sj.get("nodes", []):
            if not (nd.get("evidence") or "").strip():
                missing_evidence.append("node:" + str(nd.get("id")))
        for e in sj.get("edges", []):
            if not (e.get("evidence") or "").strip():
                missing_evidence.append(f"edge:{e.get('from')}->{e.get('to')}")
        for i, s in enumerate(sj.get("slides", [])):
            if not (s.get("evidence") or []):
                missing_evidence.append(f"slide:{i+1}")
    checks["evidence_gaps"] = missing_evidence

    passed = (checks.get("result_json") and has_case_id and
              checks.get("editable_source") and checks.get("rendered_preview"))
    checks["passed"] = bool(passed)

    out = {"checks": checks, "missing_evidence": missing_evidence}
    Path(args.out).parent.mkdir(parents=True, exist_ok=True)
    Path(args.out).write_text(json.dumps(out, ensure_ascii=False, indent=2))
    print(json.dumps({"passed": bool(passed), "evidence_gaps": len(missing_evidence)},
                     ensure_ascii=False))


if __name__ == "__main__":
    main()
```

## 说明
# 科研示意图生成与编辑

从科研材料提取实体与关系，生成可编辑 SVG 示意图并渲染预览，保留证据映射。用于装置图、结构关系图、流程图、概念示意图。

## 用途
装置、结构、关系、流程类示意图。重点是实体关系正确、层级与箭头方向对、图例与数据一致。

## 依赖
- Python 3 标准库；渲染预览需要 cairosvg 或 libreoffice（`soffice`）。
- PPTX 生成优先 python-pptx，缺省时回退到标准库生成最小合法 PPTX。

## 脚本
- `build_svg.py`：结构化 JSON → 可编辑 SVG（示意图/图表）。
- `build_pptx.py`：结构化 JSON → 可编辑 PPTX（幻灯片）。
- `render.py`：SVG→PNG/PDF、PPTX→PDF。
- `check_artifacts.py`：校验 result.json / 可编辑源文件 / 渲染预览 / 证据映射。

## 边界与限制
只做图稿/幻灯片的结构化生成与证据映射，不做统计计算、艺术插画、正文写作。


## 最小调用示例
```markdown
# 科研示意图生成与编辑 · 最小调用示例（示意，非正式案例结果）

输入：一份科研材料的 `case.json`（含正文/数据/图表描述）。

```bash
# 1. 写结构化 JSON（此处为示意内容）
cat > /app/work/figure.json <<'EOF'
{"title":"示意","nodes":[{"id":"A","label":"实体A","kind":"entity","evidence":"§2.1"}],
 "edges":[{"from":"A","to":"B","label":"激活","kind":"activates","evidence":"§2.1"}]}
EOF
# 2. 生成可编辑 SVG / PPTX
python3 scripts/build_svg.py --fig /app/work/figure.json --out /app/output/figure.svg
# 3. 渲染预览
python3 scripts/render.py --input /app/output/figure.svg --outdir /app/output
# 4. 自检
python3 scripts/check_artifacts.py --output_dir /app/output --source_json /app/work/figure.json --out /app/work/check.json
```

示意输出：`figure.svg`（可编辑）、`figure.png`/`figure.pdf`（预览）、`result.json`。
```
