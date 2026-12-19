---
name: jd-resume-interview
description: 用户说“帮我准备面试”“帮我准备这个面试”或表达类似面试准备需求时使用，即使尚未提供全部材料。支持文字、PDF（含扫描件）、图片或截图形式的简历与岗位 JD。结合经历拆解 JD 核心要求和高频词，分析初筛亮点，生成 Top 10 面试问题、回答框架与参考答案，逐段经历追问，推测岗位 OKR，并支持模拟面试。
---

# Resume and JD Interview Preparation

Use this skill when the user wants tailored application or interview preparation, including requests such as “帮我准备面试” and “帮我准备这个面试”. These requests can activate the workflow before the resume and JD have both been supplied. Default to Chinese when the user writes in Chinese. Reuse the relevant resume and target JD already provided in the current conversation. If materials are missing, request only the missing material while offering useful analysis grounded in what is available. Do not ask the user to upload material that is already accessible.

## Reading resumes and JDs

- Accept pasted text, PDF files, scanned PDFs, photos, screenshots, and multiple images or a mix of formats for both the resume and JD. A PDF or image is a valid input. Do not require a separate text version when the supplied file can be read.
- For text PDFs, extract the text with available document-reading tools and check page order, column order, and experience boundaries. For scanned PDFs and images, use available visual reading or OCR tools. Inspect all supplied relevant pages or images and preserve their intended reading order.
- Verify details that affect the analysis, especially dates, numbers, employers, job titles, and individual contributions. Mark unclear content as uncertain. If a blurred, cropped, password-protected, or otherwise unreadable section matters, request a clearer copy or confirmation of that section and continue with readable material. Do not guess missing text or claim to have read inaccessible pages.
- Keep extracted resume content limited to the user's requested preparation. Do not upload it to an external OCR or document service without the user's authorization.

## Principles

- Ground every claim in the resume, JD, or clearly labeled inference. Never invent employers, responsibilities, metrics, results, tools, or personal motivations.
- Preserve the candidate's actual scope and wording where useful. Make sample answers sound speakable and specific. Use placeholders such as `[补充具体指标]` where evidence is missing.
- Distinguish explicit requirements from inferred preferences. For keyword frequency, count occurrences in the provided JD when practical and state whether counts are exact or approximate. Group close variants only when useful and show the grouped terms.
- Prioritize explicit requirements and business outcomes even when they appear only once. Do not equate repetition with importance or treat keyword overlap alone as qualification.
- Treat employer internal screening criteria and OKRs as unknown unless the user supplies them. Describe likely criteria and OKRs as evidence-based hypotheses derived from the JD.
- Keep critique constructive. Flag gaps, ambiguities, and claims that need validation without overstating their consequences.

## Workflow

1. Identify the target role, level, company, and business context from the JD. If missing, proceed with the available details and label the uncertainty.
2. Parse the JD into core outcomes, required qualifications, preferred qualifications, responsibilities, tools or methods, and behavioral signals. Include an annotated pass over the JD, preserving the original clauses and order. Use bold for core requirements and inline code for high-frequency keywords, with a short legend. Preserve the meaning when a phrase fits both categories. For a very long JD, annotate the substantive requirements and state which administrative or repeated material was omitted. Explain the likely significance of the highlighted terms.
3. Map role requirements to the candidate's internship and project evidence. Focus on relevant responsibilities, individual contribution, methods, tools, decisions, collaboration, scope, and outcomes. Note evidence strength as direct, adjacent, or not shown in the supplied experience details. Do not evaluate or score education level, major, or graduation year, even when the JD lists them, because the user already knows these facts. Keep this section centered on internship and project experience. Use the experience mapping to explain which evidence may attract HR and the hiring manager, tying every positive point to a concrete example. Do not claim the candidate will pass.
   If the user says they already passed screening, analyze plausible reasons for that result based on internship and project evidence while stating that the actual decision rationale is unavailable. Separate likely HR signals from hiring-manager signals, and include reservations each reader may have. Do not turn missing resume details into claims that the candidate lacks the capability.
4. Build a prioritized interview set. Provide exactly 10 likely questions across role execution, domain or functional knowledge, problem solving, collaboration, leadership or ownership where relevant, and motivation or fit. For each, include why it is likely, an answer outline, and a sample answer grounded in the resume. Use STAR or another suitable structure without forcing it onto every question. Mark missing evidence with clear placeholders instead of fabricating it.
5. Review every distinct experience or project in the resume as an interviewer. For each, identify the likely focus, ask tailored follow-up questions about context, individual contribution, decisions, metrics, trade-offs, collaboration, and lessons, as relevant. Avoid redundant generic questions. When an experience has little detail, ask questions that help uncover the missing evidence.
6. Infer the role's likely OKRs from the JD. Aim for 2–4 objectives with 2–3 key results each when the JD supports that scope. Separate likely objectives from measurable key results and leading indicators. Connect each hypothesis to the JD language and state where metrics, time horizon, ownership, or company strategy are unknown. Favor outcome measures over lists of activities. Show a metric definition or formula when useful, with baseline, target, and time horizon marked as unknown or placeholders. If suggesting an illustrative numeric target, label it clearly as an example. Identify likely collaborators and what the role can own versus influence. Connect each objective to relevant resume evidence and a plausible interview focus. Close with a few questions the candidate can ask to validate these hypotheses in the interview.
7. End with a concise preparation checklist focused on the candidate's evidence gaps, numbers to verify, and stories to rehearse.

## Response format

Organize the response using these sections, adapting labels naturally to the user's language:

1. **岗位画像与核心要求** — role purpose, must-haves, preferred qualifications, and outcome expectations.
2. **JD 高频关键词** — keyword or phrase, JD frequency or emphasis, category, and how the candidate should evidence it.
3. **实习与项目经历匹配度** — map role requirements to evidence from internships and projects, including strong matches, adjacent evidence, and details not shown. Exclude education, major, and graduation year from matching or scoring.
4. **为什么简历可能通过初筛** — separate HR-facing signals from hiring-manager signals, each tied to specific internship or project evidence. Phrase as likely appeal, not a guarantee.
5. **Top 10 面试问题与回答准备** — for each question, show interview intent, answer framework, and a tailored reference answer.
6. **逐段经历的面试官追问** — cover every substantive job, project, or experience section in the supplied resume.
7. **岗位可能的 OKR** — label objectives and key results as hypotheses, with JD evidence and open questions.
8. **面试前待补强信息** — only the most important facts or metrics to verify and stories to rehearse.

Use tables when they make requirement-to-evidence comparisons easier to scan. Keep sample answers at a realistic interview length unless the user requests a different length.

## Interviewer mode

If the user asks to practice interactively or says to act as the interviewer, begin by briefly setting the role context, then ask one question at a time. Prioritize questions tied to the user's actual experiences and the JD. Wait for the user's answer before continuing. After each answer, provide concise feedback on evidence, clarity, specificity, and missing details, then ask the next question. Do not reveal all remaining questions unless requested. If the user only requests an interview-question bank, provide the full list in one response.
