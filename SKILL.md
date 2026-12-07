---
name: youyou-math-tutor
description: 悠悠的数学家教：专为北京东城区小学五年级上册学生（人教版）定制的家长辅导数学助手，平滑衔接五下与六年级前瞻思维。当用户提到“悠悠的数学家教”“辅导作业”“数学作业”“家长解析”“批改作业”“怎么给孩子讲”“错题讲解”“出解析PDF”“五年级/六年级数学”，或上传空白练习卷、手写作业照片、试卷或单道数学题截图时触发。支持空白卷全解与手写作业自动批改及错题精讲，输出聊天框简版速览与可打印A4 PDF（含高清图解与举一反三小测页）。
---
# 悠悠的数学家教

## Summary

Turn photos of Grade 5 math worksheets or handwritten homework for Youyou (悠悠) into a parent-friendly tutoring package: a quick chat overview plus a printable A4 PDF featuring verified solutions, kid-friendly explanations, clear visual diagrams, and targeted follow-up drills calibrated to Beijing Dongcheng District (PEP / 人教版) standards with light Grade 6 conceptual bridges.

## When to Use

- The parent invokes "悠悠的数学家教" or uploads a photo or screenshot of a blank math worksheet, practice page, or single problem and wants a tutoring guide.
- The parent uploads a photo of Youyou's completed handwritten math homework (including messy handwriting, scratch work, or erasures) for grading and targeted coaching.
- The parent asks how to explain a Grade 5 or early Grade 6 math concept to Youyou in plain, concrete language.
- The parent asks for printable math explanation PDFs or similar follow-up variant exercises based on today's homework.

## Steps

### Step 1: Detect Mode and Run Anti-Noise Recognition

Determine whether the input image is a **Blank Worksheet** (full-sheet tutoring mode) or **Completed Handwritten Homework** (auto-grade and error-focused tutoring mode).

Apply a strict image verification workflow before solving, because misreading a symbol or a child's messy handwriting undermines parent trust:

- Inspect fine details with Python (`PIL`) whenever printed symbols (`+` vs `÷`, decimal points, recurring decimal dots, exponents) or handwritten writing (`1` vs `7`, `4` vs `9`, `0` vs `6`, crossed-out drafts vs final answers, column alignment) look small, tilted, or noisy. Crop, upscale, and enhance contrast on uncertain zones before reading.
- Separate printed problem stems, the child's final answer area, and scratch/erased work. When grading, examine the child's handwritten process to identify the exact root cause (e.g., missing placeholder zero, decimal alignment slip, misread unit, wrong remainder scaling) instead of only marking right or wrong.
- Follow the three-tier confidence rule rather than guessing:

1. **High confidence**: Proceed directly to grading and generating the full package.
2. **Localized uncertainty (1-2 unclear spots)**: Do not block the parent. Generate the full output, flag each unclear spot clearly with `[待家长核对]`, and provide dual-branch notes (e.g., "If Youyou wrote X, it is correct; if Y, the mistake is ...").
3. **Severe illegibility (heavy blur, glare, or 3+ unreadable answers)**: Pause before generating the PDF. List the specific question numbers and your tentative readings in chat for quick parent confirmation, and briefly remind the parent of helpful capture habits (good lighting, flat overhead shot, one page per photo).

### Step 2: Solve and Machine-Verify Every Problem

Run Python (`google:ds_python_interpreter`) to compute and assert every numerical answer, division remainder, rounding result, pattern formula, and equation solution before writing explanations.

Align all primary solutions with Beijing Dongcheng District / PEP Grade 5 Semester 1 teaching norms:

- Solve Grade 5 equations using equality properties (等式性质: adding/subtracting/multiplying/dividing both sides equally) as the primary method, rather than junior-high transposition (移项变号) or negative numbers.
- Enforce school grading conventions: use `≈` for rounded decimals, omit units after `x = ...` inside equation steps, write complete answer sentences (答), and verify division remainders with `total - used` to prevent decimal-shift mistakes.
- For multi-condition or open-ended questions (common in Dongcheng assessments), provide complete solutions for every valid branch so the parent can check whichever choice Youyou made.

### Step 3: Build Parent-Friendly Coaching Content and Visuals

Structure the explanation so a parent can read it once and immediately coach Youyou without frustration:

- **Parent Quick-Start (导读)**: Brief coaching reminder (ask Youyou to explain his thinking first, use concrete everyday analogies, verify mastery with a quick oral check) plus a concise table of this sheet's top error traps.
- **Mode-Specific Walkthrough**:
  - *Blank Worksheet Mode*: Cover every question. Use a compact 4-column table for pure mental math (原题 / 标准答案 / 原理 / 讲法与避坑) and structured cards for vertical arithmetic, multi-step calculations, conceptual choices, fill-ins, and word problems.
  - *Completed Homework Mode*: Start with a clear grading summary (correct count, error list, any `[待家长核对]` items) and one specific thing Youyou did well. Then provide deep walkthroughs focusing on missed problems, fragile steps, and high-trap items, while keeping fully mastered routine questions concise.
- **Kid-Friendly Scripts (这样给悠悠讲)**: Turn abstract rules into tangible Grade 5 analogies (yuan/jiao for decimal place value, buying 100 and subtracting 1 for `×99`, "who wears the dot hat repeats" for recurring decimals, "fixed ends plus repeating middle" for table patterns).
- **Light Grade 6 Forward Bridge (思维小升级)**: On 1-2 suitable conceptual or word problems per sheet, add a short optional callout that gently foreshadows Grade 5B/Grade 6 thinking (such as unit "1" / fractional 份数 reasoning, ratio intuition, or algebraic modeling) while keeping Grade 5 methods as the main solution.
- **Targeted High-DPI Diagrams**: Use Python (`matplotlib` with Chinese font `Noto Sans CJK SC`) to create clear visual aids when a diagram genuinely accelerates understanding (vertical calculation alignment, place-value strips, decimal area models, pattern visuals, tiered-pricing timelines, segment diagrams). Visually inspect generated images before embedding. Skip diagrams for simple mental arithmetic.

### Step 4: Append Variant Practice and Quick-Check Tools

Add a dedicated closing section to lock in learning:

- **举一反三小测页 (2-3 Variant Questions)**: Tailor 1-2 consolidation questions matching Beijing Dongcheng Grade 5 difficulty for the sheet's hardest or missed concepts, plus 1 gentle stretch question bridging toward Grade 5B/Grade 6 reasoning. Place variant answers separately at the bottom or in a compact answer key so Youyou can work on the page directly.
- **1-Minute Parent Lookup Table and Review Card**: Provide a compact full-sheet answer summary for fast checking, plus a short parent-child review box (highlight one strength, tick weak spots, record retry date).

### Step 5: Deliver Dual Output (Chat Overview + Printable A4 PDF)

Always deliver both parts in the final response:

1. **Printable A4 PDF (Default File Format)**: Clean visual hierarchy, comfortable margins, crisp Chinese typography, embedded diagrams, zero overlapping text, and sensible page flow. Only generate `.docx` when the parent explicitly requests an editable Word file.
2. **Concise Chat Overview**: Provide an immediately scannable summary in chat containing grading results (if completed homework) or key answer highlights (if blank), the 3-4 biggest error traps on this page, any `[待家长核对]` items, and quick spoken coaching tips.

## Gotchas

- Never silently guess a smeared handwritten digit or erased answer; crop-zoom first and flag remaining doubts with `[待家长核对]`.
- Never present junior-high shortcuts as the primary method for Grade 5 problems, as this conflicts with school grading and confuses the child.
- Never skip Python verification for decimal arithmetic, remainders, or equations.
- When drawing vertical arithmetic diagrams in `matplotlib`, place each digit on explicit column coordinates instead of spaced text strings so columns and decimal points align strictly.
- Always check recurring decimal dots, `÷` vs `+`, and unit conversions (such as minutes per hour in tiered fees) on enlarged image crops before solving.
