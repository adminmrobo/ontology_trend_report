**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 왜 지금 온톨로지인가 — 연구실 리포트(동향)

AI 에이전트가 늘면서 30년 넘은 개념인 온톨로지가 다시 주목받는 현상을 발표·표준·숫자로 정리한 리포트입니다. **기준 시점 2026년 11월 13일.** 저자의 의견이나 전망은 담지 않습니다.

사이트: https://adminmrobo.github.io/ontology_trend_report/

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 구성

| 장 | 내용 |
|---|---|
| 1 한눈에 보기 | 무슨 일이 · 언제 · 누가 · 무엇이 달라지나 |
| 2 들어가며 | 박사의 인사와 리포트가 답할 질문 세 가지 |
| 3 무슨 일이 있었나 | 2025-09 ~ 2026-11 발표 타임라인 12건 |
| 4 배경 | 온톨로지의 뜻, 이정표, "왜 지금"에 대한 설명 |
| 5 숫자로 보기 | Gartner 2027년 예측, Palantir 분기 매출(그림 5-1), Google 지식 그래프 규모 |
| 6 반응과 쟁점 | 입장 A(먼저 갖춘다) · 입장 B(좁게 시작한다) |
| 7 아직 모르는 것 | 확인되지 않은 것과 다음에 볼 일정 |
| 8~10 | 맺음말(다음에 볼 일정), 용어 풀이, 출처 28건(접속일 2026-11-13) |
| 박사의 메모 | 장마다 한 상자 (8개). 용어·헷갈리기 쉬운 점·이전 흐름 연결만, 의견 없음 |
| 지식 색인 · 꾸러미 | `#kg`, `#export` — 노드 79 · 관계 129 · 문헌 28 |

## 파일

| 경로 | 내용 |
|---|---|
| `index.html` | 완성 페이지 (한 파일, 외부 요청은 글꼴 하나) |
| `src/index.src.html` | 본문 원본 (지식 색인을 붙이기 전) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` 생성 |
| `tools/build.sh` | 원본 → 그림 넣기 → 지식 색인 조립 → 점검 |
| `kg/check_report.md` | 점검 결과 (오류 0) |
| `kg/registry_additions.json` | `KG_00_registry.json`에 더할 새 ID 56개 |
| `docs/image_spec.md` | 박사 그림 배치와 받을 그림(표지 장면, 진지한 표정) 생성 지시문 |

다시 만들기: `ahnboat_lab_explainer` 저장소를 같은 폴더 옆에 두고 `sh tools/build.sh`.

글 · 안상선 ((주)M-Robo 대표)

---

<a id="en"></a>

# Why ontology now — lab report (trends)

A report summarizing, through announcements, standards, and figures, why ontology, a concept more than 30 years old, is drawing renewed attention as AI agents spread. **Reference date: November 13, 2026.** It contains no author opinions or forecasts.

Site: https://adminmrobo.github.io/ontology_trend_report/index.en.html

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Content |
|---|---|
| 1 At a glance | What happened · when · who · what changes |
| 2 Introduction | The Doctor's greeting and three questions this report answers |
| 3 What happened | Announcement timeline of 12 events, 2025-09 to 2026-11 |
| 4 Background | What ontology means, milestones, and an explanation of "why now" |
| 5 Looking at the numbers | Gartner's 2027 forecast, Palantir quarterly revenue (Figure 5-1), Google knowledge graph scale |
| 6 Reactions and debates | Position A (build the foundation first) · Position B (start narrow) |
| 7 What we don't know yet | Unconfirmed points and the next schedule to watch |
| 8~10 | Closing note (next schedule), glossary, 28 sources (accessed 2026-11-13) |
| The Doctor's note | One box per chapter (8 total). Terms, easy-to-confuse points, and links to earlier threads only; no opinions. |
| Knowledge index · package | `#kg`, `#export` — 79 nodes · 129 relations · 28 documents |

## Files

| Path | Content |
|---|---|
| `index.html` | Finished page (single file; one external request for a font) |
| `src/index.src.html` | Body source (before the knowledge index is attached) |
| `tools/build_kg.py` | Generates `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Source → insert figures → assemble knowledge index → check |
| `kg/check_report.md` | Check result (0 errors) |
| `kg/registry_additions.json` | 56 new IDs to add to `KG_00_registry.json` |
| `docs/image_spec.md` | Figure placement for the Doctor and generation instructions for the needed figures (cover scene, serious expression) |

To rebuild: place the `ahnboat_lab_explainer` repository in the same folder next to this one, then run `sh tools/build.sh`.

Written by Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 为什么是现在谈本体——实验室报告（动向）

随着 AI 智能体增多，一个有 30 多年历史的概念——本体——重新受到关注，本报告以发布资料、标准和数字进行梳理。**基准时点 2026 年 11 月 13 日。** 不包含作者的意见或预测。

网站：https://adminmrobo.github.io/ontology_trend_report/index.zh.html

## 语言

本系列有韩语原版和 6 个外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 章 | 内容 |
|---|---|
| 1 概览 | 发生了什么 · 何时 · 谁 · 有何变化 |
| 2 引言 | 博士的问候以及本报告要回答的三个问题 |
| 3 发生了什么 | 2025-09 ~ 2026-11 发布时间线 12 项 |
| 4 背景 | 本体的含义、里程碑，以及“为什么是现在”的说明 |
| 5 数字看趋势 | Gartner 2027 年预测、Palantir 季度收入（图 5-1）、Google 知识图谱规模 |
| 6 反应与争论 | 立场 A（先行建设）· 立场 B（从小处着手） |
| 7 尚不清楚的内容 | 尚未确认的事项以及接下来需要关注的日程 |
| 8~10 | 结语（后续日程）、术语解释、28 项出处（访问日期 2026-11-13） |
| 博士的备注 | 每章一个提示框（共 8 个）。仅提供术语、易混淆之处以及与前文的联系，不含意见 |
| 知识索引 · 文献包 | `#kg`、`#export` — 节点 79 · 关系 129 · 文献 28 |

## 文件

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单一文件，外部请求仅一个字体） |
| `src/index.src.html` | 正文原稿（嵌入知识索引之前） |
| `tools/build_kg.py` | 生成 `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | 原稿 → 插入图示 → 组装知识索引 → 检查 |
| `kg/check_report.md` | 检查结果（错误 0） |
| `kg/registry_additions.json` | 需要添加到 `KG_00_registry.json` 的新 ID 共 56 个 |
| `docs/image_spec.md` | 博士的图示位置及待制作图片（封面场景、认真表情）的生成指令 |

重新生成：将 `ahnboat_lab_explainer` 仓库放在同一目录下，执行 `sh tools/build.sh`。

撰文 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# なぜ今オントロジーなのか — 研究室レポート（動向）

AIエージェントが増える中で、30年以上前の概念であるオントロジーが再び注目されている現象を、発表・標準・数字で整理したレポートです。**基準時点 2026年11月13日。** 著者の意見や見通しは含みません。

サイト：https://adminmrobo.github.io/ontology_trend_report/index.ja.html

## 言語

このシリーズは、韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 章 | 内容 |
|---|---|
| 1 ひと目で見る | 何が・いつ・誰が・何が変わるか |
| 2 はじめに | 博士の挨拶と、このレポートが答える3つの問い |
| 3 何が起きたか | 2025-09〜2026-11 の発表タイムライン12件 |
| 4 背景 | オントロジーの意味、マイルストーン、「なぜ今」の説明 |
| 5 数字で見る | Gartnerの2027年予測、Palantirの四半期売上（図5-1）、Google知識グラフの規模 |
| 6 反応と論点 | 立場A（先に整える）・立場B（小さく始める） |
| 7 まだわかっていないこと | 未確認のことと、次に見るべき日程 |
| 8~10 | むすび（次に見る日程）、用語解説、出典28件（アクセス日 2026-11-13） |
| 博士のメモ | 章ごとに一つの箱（8つ）。用語・紛らわしい点・前の流れとのつながりだけで、意見は含みません |
| 知識索引 · パッケージ | `#kg`、`#export` — ノード 79 · 関係 129 · 文献 28 |

## ファイル

| 経路 | 内容 |
|---|---|
| `index.html` | 完成ページ（一つのファイル、外部リクエストはフォント一つ） |
| `src/index.src.html` | 本文の原本（知識索引を付ける前） |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` を生成 |
| `tools/build.sh` | 原本 → 図の差し込み → 知識索引の組み立て → 点検 |
| `kg/check_report.md` | 点検結果（エラー 0） |
| `kg/registry_additions.json` | `KG_00_registry.json` に追加する新しいID 56件 |
| `docs/image_spec.md` | 博士の図の配置と、受け取る図（表紙の場面、真剣な表情）の生成指示文 |

作り直し：`ahnboat_lab_explainer` リポジトリを同じフォルダの隣に置いて `sh tools/build.sh`。

執筆 · 安商善（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Nega endi ontologiya — tadqiqot hisoboti (trend)

AI agentlar koʻpaygani sari 30 yildan ortiq yoshdagi ontologiya tushunchasi yana diqqat markaziga chiqmoqda. Bu hisobot e’lonlar, standartlar va raqamlar asosida tuzilgan. **Holat sanasi: 2026-yil 13-noyabr.** Muallifning fikri yoki bashorati kiritilmagan.

Sayt: https://adminmrobo.github.io/ontology_trend_report/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys sahifasiga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma

| bob | Mazmun |
|---|---|
| 1 Bir qarashda | nima bo'ldi · qachon · kim · nima o'zgardi |
| 2 Kirish | Doktorning salomi va hisobot javob beradigan uchta savol |
| 3 Nima bo'ldi | 2025-09 ~ 2026-11 e'lonlari vaqt jadvali, 12 ta |
| 4 Fon | Ontologiyaning ta'rifi, bosqichlar va "nega endi" haqida |
| 5 Raqamlarda | Gartnerning 2027 yil prognozi, Palantirning choraklik daromadi (rasm 5-1), Google bilim grafigi hajmi |
| 6 Munosabat va bahs | A pozitsiya (avval tayyorlanadi) · B pozitsiya (tordan boshlanadi) |
| 7 Hali noma'lum | Tasdiqlanmagan masalalar va keyingi kuzatiladigan muddatlar |
| 8~10 | Xulosa (keyingi kuzatuv muddatlari), atamalar izohi, 28 ta manba (kirish sanasi 2026-11-13) |
| Doktorning eslatmasi | Har bob uchun bitta quti (8 ta). Atamalar, chalkashtiradigan joylar va oldingi oqim bilan bog'liqlik, fikr yo'q |
| Bilimlar indeksi · to'plam | `#kg`, `#export` — tugun 79 · munosabat 129 · manba 28 |

## Fayllar

| Yo'l | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi so'rov faqat shrift uchun) |
| `src/index.src.html` | Asl matn (bilimlar indeksi qo'shilishidan oldin) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` yaratildi |
| `tools/build.sh` | Asl matn → rasm joylash → bilimlar indeksini yig'ish → tekshiruv |
| `kg/check_report.md` | Tekshiruv natijasi (xatolar 0) |
| `kg/registry_additions.json` | `KG_00_registry.json` ga qo'shiladigan 56 ta yangi ID |
| `docs/image_spec.md` | Doktor rasmlarini joylash va olinadigan rasmlar (muqova sahnasi, jiddiy ifoda) uchun yaratish ko'rsatmasi |

Qayta yaratish: `ahnboat_lab_explainer` omborini yonma-yon papkaga qo'yib, `sh tools/build.sh` ni ishga tushiring.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Почему онтология сейчас — лабораторный обзор (тренды)

Обзор о том, почему онтология — концепция старше 30 лет — снова привлекает внимание по мере роста числа ИИ-агентов, по анонсам, стандартам и цифрам. **Дата отсчёта 13 ноября 2026 г.** Мнения и прогнозы автора не включены.

Сайт: https://adminmrobo.github.io/ontology_trend_report/index.ru.html

## Язык

Этот цикл доступен в оригинале на корейском и в шести зарубежных версиях.

- Выбор: в верхнем меню выберите язык в поле 🌐 или используйте баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Глава | Содержание |
|---|---|
| 1 Обзор в одном взгляде | что произошло · когда · кто · что меняется |
| 2 Введение | Приветствие Доктора и три вопроса, на которые отвечает обзор |
| 3 Что произошло | Хронология публикаций 2025-09 ~ 2026-11: 12 записей |
| 4 Предыстория | Определение онтологии, вехи и объяснение «почему сейчас» |
| 5 Цифры | Прогноз Gartner на 2027 г., квартальная выручка Palantir (рис. 5-1), масштаб графа знаний Google |
| 6 Реакции и спорные вопросы | Позиция A (сначала построить основу) · позиция B (начать с узкой задачи) |
| 7 Что пока неизвестно | Что не подтверждено и какие сроки ждать дальше |
| 8~10 | Заключение (что ждать дальше), пояснение терминов, 28 источников (дата обращения 2026-11-13) |
| Заметка доктора | По одной врезке в каждой главе (8 шт.). Только термины, частые путаницы и связь с предыдущим; без мнений |
| Указатель знаний · пакет | `#kg`, `#export` — узлов 79 · связей 129 · документов 28 |

## Файлы

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, внешний запрос — один шрифт) |
| `src/index.src.html` | Исходный текст (до вставки указателя знаний) |
| `tools/build_kg.py` | Создаются `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Исходник → вставка рисунков → сборка указателя → проверка |
| `kg/check_report.md` | Результат проверки (ошибок 0) |
| `kg/registry_additions.json` | 56 новых ID, которые нужно добавить в `KG_00_registry.json` |
| `docs/image_spec.md` | Размещение иллюстраций Доктора и промпты для будущих рисунков (сцена обложки, серьёзное выражение) |

Пересборка: положите репозиторий `ahnboat_lab_explainer` рядом в ту же папку и выполните `sh tools/build.sh`.

Автор · Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Vì sao bây giờ là bản thể học — Báo cáo nghiên cứu (xu hướng)

Báo cáo này tổng hợp bằng công bố, tiêu chuẩn và số liệu về hiện tượng khái niệm bản thể học hơn 30 năm tuổi được chú ý trở lại cùng với sự gia tăng của tác tử AI. **Mốc thời điểm 13 tháng 11 năm 2026.** Không đưa ý kiến hay dự đoán của tác giả.

Trang: https://adminmrobo.github.io/ontology_trend_report/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| chương | Nội dung |
|---|---|
| 1 Tổng quan trong một trang | Chuyện gì xảy ra · khi nào · ai · điều gì thay đổi |
| 2 Mở đầu | Lời chào của Tiến sĩ và ba câu hỏi mà báo cáo trả lời |
| 3 Đã xảy ra chuyện gì | Dòng thời gian 12 công bố từ 2025-09 đến 2026-11 |
| 4 Bối cảnh | Định nghĩa bản thể học, các cột mốc và giải thích "vì sao bây giờ" |
| 5 Nhìn bằng số liệu | Dự báo Gartner 2027, doanh thu quý của Palantir (hình 5-1), quy mô đồ thị tri thức của Google |
| 6 Phản ứng và tranh luận | Lập trường A (chuẩn bị trước) · lập trường B (bắt đầu hẹp) |
| 7 Điều chưa biết | Điều chưa xác nhận và lịch trình cần theo dõi tiếp |
| 8~10 | Lời kết (lịch trình tiếp theo), chú giải thuật ngữ, 28 nguồn (truy cập 2026-11-13) |
| Ghi chú của Tiến sĩ | Mỗi chương một khung (8 khung). Chỉ có thuật ngữ, điểm dễ nhầm và liên hệ với mạch trước, không có ý kiến |
| Chỉ mục tri thức · gói | `#kg`, `#export` — 79 nút · 129 quan hệ · 28 tài liệu |

## Tệp

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `src/index.src.html` | Bản nội dung gốc (trước khi gắn chỉ mục tri thức) |
| `tools/build_kg.py` | Tạo `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Bản gốc → chèn hình → lắp chỉ mục tri thức → kiểm tra |
| `kg/check_report.md` | Kết quả kiểm tra (0 lỗi) |
| `kg/registry_additions.json` | 56 ID mới cần thêm vào `KG_00_registry.json` |
| `docs/image_spec.md` | Chỉ dẫn tạo bố cục hình minh họa của Tiến sĩ và hình cần có (cảnh bìa, vẻ mặt nghiêm túc) |

Dựng lại: đặt kho `ahnboat_lab_explainer` cạnh thư mục này rồi chạy `sh tools/build.sh`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Why ontology now — lab report (trends)

A report organizing, through announcements, standards, and figures, why ontologies, a concept more than 30 years old, are drawing renewed attention as AI agents spread. **As of November 13, 2026.** It contains no opinions or forecasts from the author.

Site: https://adminmrobo.github.io/ontology_trend_report/index.en.html

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Content |
|---|---|
| 1 At a glance | What happened · when · who · what changes |
| 2 Introduction | The Doctor's greeting and three questions this report answers |
| 3 What happened | Announcement timeline of 12 events, 2025-09 to 2026-11 |
| 4 Background | What ontology means, milestones, and an explanation of "why now" |
| 5 Looking at the numbers | Gartner's 2027 forecast, Palantir quarterly revenue (Figure 5-1), Google knowledge graph scale |
| 6 Reactions and debates | Position A (build the foundation first) · Position B (start narrow) |
| 7 What we don't know yet | Unconfirmed points and the next schedule to watch |
| 8~10 | Closing note (next schedule), glossary, 28 sources (accessed 2026-11-13) |
| The Doctor's note | One box per chapter (8 total). Terms, easy-to-confuse points, and links to earlier threads only; no opinions. |
| Knowledge index · package | `#kg`, `#export` — 79 nodes · 129 relations · 28 documents |

## Files

| Path | Content |
|---|---|
| `index.html` | Finished page (single file; one external request for a font) |
| `src/index.src.html` | Body source (before the knowledge index is attached) |
| `tools/build_kg.py` | Generates `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Source → insert figures → assemble knowledge index → check |
| `kg/check_report.md` | Check result (0 errors) |
| `kg/registry_additions.json` | 56 new IDs to add to `KG_00_registry.json` |
| `docs/image_spec.md` | Figure placement for the Doctor and generation instructions for the needed figures (cover scene, serious expression) |

To rebuild: place the `ahnboat_lab_explainer` repository in the same folder next to this one, then run `sh tools/build.sh`.

Written by Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="en"></a>

# Why ontology now — lab report (trends)

A report summarizing, through announcements, standards, and figures, why ontology, a concept more than 30 years old, is drawing renewed attention as AI agents spread. **Reference date: November 13, 2026.** It contains no author opinions or forecasts.

Site: https://adminmrobo.github.io/ontology_trend_report/index.en.html

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Content |
|---|---|
| 1 At a glance | What happened · when · who · what changes |
| 2 Introduction | The Doctor's greeting and three questions this report answers |
| 3 What happened | Announcement timeline of 12 events, 2025-09 to 2026-11 |
| 4 Background | What ontology means, milestones, and an explanation of "why now" |
| 5 Looking at the numbers | Gartner's 2027 forecast, Palantir quarterly revenue (Figure 5-1), Google knowledge graph scale |
| 6 Reactions and debates | Position A (build the foundation first) · Position B (start narrow) |
| 7 What we don't know yet | Unconfirmed points and the next schedule to watch |
| 8~10 | Closing note (next schedule), glossary, 28 sources (accessed 2026-11-13) |
| The Doctor's note | One box per chapter (8 total). Terms, easy-to-confuse points, and links to earlier threads only; no opinions. |
| Knowledge index · package | `#kg`, `#export` — 79 nodes · 129 relations · 28 documents |

## Files

| Path | Content |
|---|---|
| `index.html` | Finished page (single file; one external request for a font) |
| `src/index.src.html` | Body source (before the knowledge index is attached) |
| `tools/build_kg.py` | Generates `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Source → insert figures → assemble knowledge index → check |
| `kg/check_report.md` | Check result (0 errors) |
| `kg/registry_additions.json` | 56 new IDs to add to `KG_00_registry.json` |
| `docs/image_spec.md` | Figure placement for the Doctor and generation instructions for the needed figures (cover scene, serious expression) |

To rebuild: place the `ahnboat_lab_explainer` repository in the same folder next to this one, then run `sh tools/build.sh`.

Written by Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 为什么是现在谈本体——实验室报告（动向）

随着 AI 智能体增多，一个有 30 多年历史的概念——本体——重新受到关注，本报告以发布资料、标准和数字进行梳理。**基准时点 2026 年 11 月 13 日。** 不包含作者的意见或预测。

网站：https://adminmrobo.github.io/ontology_trend_report/index.zh.html

## 语言

本系列有韩语原版和 6 个外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 章 | 内容 |
|---|---|
| 1 概览 | 发生了什么 · 何时 · 谁 · 有何变化 |
| 2 引言 | 博士的问候以及本报告要回答的三个问题 |
| 3 发生了什么 | 2025-09 ~ 2026-11 发布时间线 12 项 |
| 4 背景 | 本体的含义、里程碑，以及“为什么是现在”的说明 |
| 5 数字看趋势 | Gartner 2027 年预测、Palantir 季度收入（图 5-1）、Google 知识图谱规模 |
| 6 反应与争论 | 立场 A（先行建设）· 立场 B（从小处着手） |
| 7 尚不清楚的内容 | 尚未确认的事项以及接下来需要关注的日程 |
| 8~10 | 结语（后续日程）、术语解释、28 项出处（访问日期 2026-11-13） |
| 博士的备注 | 每章一个提示框（共 8 个）。仅提供术语、易混淆之处以及与前文的联系，不含意见 |
| 知识索引 · 文献包 | `#kg`、`#export` — 节点 79 · 关系 129 · 文献 28 |

## 文件

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单一文件，外部请求仅一个字体） |
| `src/index.src.html` | 正文原稿（嵌入知识索引之前） |
| `tools/build_kg.py` | 生成 `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | 原稿 → 插入图示 → 组装知识索引 → 检查 |
| `kg/check_report.md` | 检查结果（错误 0） |
| `kg/registry_additions.json` | 需要添加到 `KG_00_registry.json` 的新 ID 共 56 个 |
| `docs/image_spec.md` | 博士的图示位置及待制作图片（封面场景、认真表情）的生成指令 |

重新生成：将 `ahnboat_lab_explainer` 仓库放在同一目录下，执行 `sh tools/build.sh`。

撰文 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# なぜ今オントロジーなのか — 研究室レポート（動向）

AIエージェントが増える中で、30年以上前の概念であるオントロジーが再び注目されている現象を、発表・標準・数字で整理したレポートです。**基準時点 2026年11月13日。** 著者の意見や見通しは含みません。

サイト：https://adminmrobo.github.io/ontology_trend_report/index.ja.html

## 言語

このシリーズは、韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 章 | 内容 |
|---|---|
| 1 ひと目で見る | 何が・いつ・誰が・何が変わるか |
| 2 はじめに | 博士の挨拶と、このレポートが答える3つの問い |
| 3 何が起きたか | 2025-09〜2026-11 の発表タイムライン12件 |
| 4 背景 | オントロジーの意味、マイルストーン、「なぜ今」の説明 |
| 5 数字で見る | Gartnerの2027年予測、Palantirの四半期売上（図5-1）、Google知識グラフの規模 |
| 6 反応と論点 | 立場A（先に整える）・立場B（小さく始める） |
| 7 まだわかっていないこと | 未確認のことと、次に見るべき日程 |
| 8~10 | むすび（次に見る日程）、用語解説、出典28件（アクセス日 2026-11-13） |
| 博士のメモ | 章ごとに一つの箱（8つ）。用語・紛らわしい点・前の流れとのつながりだけで、意見は含みません |
| 知識索引 · パッケージ | `#kg`、`#export` — ノード 79 · 関係 129 · 文献 28 |

## ファイル

| 経路 | 内容 |
|---|---|
| `index.html` | 完成ページ（一つのファイル、外部リクエストはフォント一つ） |
| `src/index.src.html` | 本文の原本（知識索引を付ける前） |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` を生成 |
| `tools/build.sh` | 原本 → 図の差し込み → 知識索引の組み立て → 点検 |
| `kg/check_report.md` | 点検結果（エラー 0） |
| `kg/registry_additions.json` | `KG_00_registry.json` に追加する新しいID 56件 |
| `docs/image_spec.md` | 博士の図の配置と、受け取る図（表紙の場面、真剣な表情）の生成指示文 |

作り直し：`ahnboat_lab_explainer` リポジトリを同じフォルダの隣に置いて `sh tools/build.sh`。

執筆 · 安商善（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Nega endi ontologiya — tadqiqot hisoboti (trend)

AI agentlar koʻpaygani sari 30 yildan ortiq yoshdagi ontologiya tushunchasi yana diqqat markaziga chiqmoqda. Bu hisobot e’lonlar, standartlar va raqamlar asosida tuzilgan. **Holat sanasi: 2026-yil 13-noyabr.** Muallifning fikri yoki bashorati kiritilmagan.

Sayt: https://adminmrobo.github.io/ontology_trend_report/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys sahifasiga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma

| bob | Mazmun |
|---|---|
| 1 Bir qarashda | nima bo'ldi · qachon · kim · nima o'zgardi |
| 2 Kirish | Doktorning salomi va hisobot javob beradigan uchta savol |
| 3 Nima bo'ldi | 2025-09 ~ 2026-11 e'lonlari vaqt jadvali, 12 ta |
| 4 Fon | Ontologiyaning ta'rifi, bosqichlar va "nega endi" haqida |
| 5 Raqamlarda | Gartnerning 2027 yil prognozi, Palantirning choraklik daromadi (rasm 5-1), Google bilim grafigi hajmi |
| 6 Munosabat va bahs | A pozitsiya (avval tayyorlanadi) · B pozitsiya (tordan boshlanadi) |
| 7 Hali noma'lum | Tasdiqlanmagan masalalar va keyingi kuzatiladigan muddatlar |
| 8~10 | Xulosa (keyingi kuzatuv muddatlari), atamalar izohi, 28 ta manba (kirish sanasi 2026-11-13) |
| Doktorning eslatmasi | Har bob uchun bitta quti (8 ta). Atamalar, chalkashtiradigan joylar va oldingi oqim bilan bog'liqlik, fikr yo'q |
| Bilimlar indeksi · to'plam | `#kg`, `#export` — tugun 79 · munosabat 129 · manba 28 |

## Fayllar

| Yo'l | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi so'rov faqat shrift uchun) |
| `src/index.src.html` | Asl matn (bilimlar indeksi qo'shilishidan oldin) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` yaratildi |
| `tools/build.sh` | Asl matn → rasm joylash → bilimlar indeksini yig'ish → tekshiruv |
| `kg/check_report.md` | Tekshiruv natijasi (xatolar 0) |
| `kg/registry_additions.json` | `KG_00_registry.json` ga qo'shiladigan 56 ta yangi ID |
| `docs/image_spec.md` | Doktor rasmlarini joylash va olinadigan rasmlar (muqova sahnasi, jiddiy ifoda) uchun yaratish ko'rsatmasi |

Qayta yaratish: `ahnboat_lab_explainer` omborini yonma-yon papkaga qo'yib, `sh tools/build.sh` ni ishga tushiring.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Почему онтология сейчас — лабораторный обзор (тренды)

Обзор о том, почему онтология — концепция старше 30 лет — снова привлекает внимание по мере роста числа ИИ-агентов, по анонсам, стандартам и цифрам. **Дата отсчёта 13 ноября 2026 г.** Мнения и прогнозы автора не включены.

Сайт: https://adminmrobo.github.io/ontology_trend_report/index.ru.html

## Язык

Этот цикл доступен в оригинале на корейском и в шести зарубежных версиях.

- Выбор: в верхнем меню выберите язык в поле 🌐 или используйте баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Глава | Содержание |
|---|---|
| 1 Обзор в одном взгляде | что произошло · когда · кто · что меняется |
| 2 Введение | Приветствие Доктора и три вопроса, на которые отвечает обзор |
| 3 Что произошло | Хронология публикаций 2025-09 ~ 2026-11: 12 записей |
| 4 Предыстория | Определение онтологии, вехи и объяснение «почему сейчас» |
| 5 Цифры | Прогноз Gartner на 2027 г., квартальная выручка Palantir (рис. 5-1), масштаб графа знаний Google |
| 6 Реакции и спорные вопросы | Позиция A (сначала построить основу) · позиция B (начать с узкой задачи) |
| 7 Что пока неизвестно | Что не подтверждено и какие сроки ждать дальше |
| 8~10 | Заключение (что ждать дальше), пояснение терминов, 28 источников (дата обращения 2026-11-13) |
| Заметка доктора | По одной врезке в каждой главе (8 шт.). Только термины, частые путаницы и связь с предыдущим; без мнений |
| Указатель знаний · пакет | `#kg`, `#export` — узлов 79 · связей 129 · документов 28 |

## Файлы

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, внешний запрос — один шрифт) |
| `src/index.src.html` | Исходный текст (до вставки указателя знаний) |
| `tools/build_kg.py` | Создаются `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Исходник → вставка рисунков → сборка указателя → проверка |
| `kg/check_report.md` | Результат проверки (ошибок 0) |
| `kg/registry_additions.json` | 56 новых ID, которые нужно добавить в `KG_00_registry.json` |
| `docs/image_spec.md` | Размещение иллюстраций Доктора и промпты для будущих рисунков (сцена обложки, серьёзное выражение) |

Пересборка: положите репозиторий `ahnboat_lab_explainer` рядом в ту же папку и выполните `sh tools/build.sh`.

Автор · Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Vì sao bây giờ là bản thể học — Báo cáo nghiên cứu (xu hướng)

Báo cáo này tổng hợp bằng công bố, tiêu chuẩn và số liệu về hiện tượng khái niệm bản thể học hơn 30 năm tuổi được chú ý trở lại cùng với sự gia tăng của tác tử AI. **Mốc thời điểm 13 tháng 11 năm 2026.** Không đưa ý kiến hay dự đoán của tác giả.

Trang: https://adminmrobo.github.io/ontology_trend_report/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| chương | Nội dung |
|---|---|
| 1 Tổng quan trong một trang | Chuyện gì xảy ra · khi nào · ai · điều gì thay đổi |
| 2 Mở đầu | Lời chào của Tiến sĩ và ba câu hỏi mà báo cáo trả lời |
| 3 Đã xảy ra chuyện gì | Dòng thời gian 12 công bố từ 2025-09 đến 2026-11 |
| 4 Bối cảnh | Định nghĩa bản thể học, các cột mốc và giải thích "vì sao bây giờ" |
| 5 Nhìn bằng số liệu | Dự báo Gartner 2027, doanh thu quý của Palantir (hình 5-1), quy mô đồ thị tri thức của Google |
| 6 Phản ứng và tranh luận | Lập trường A (chuẩn bị trước) · lập trường B (bắt đầu hẹp) |
| 7 Điều chưa biết | Điều chưa xác nhận và lịch trình cần theo dõi tiếp |
| 8~10 | Lời kết (lịch trình tiếp theo), chú giải thuật ngữ, 28 nguồn (truy cập 2026-11-13) |
| Ghi chú của Tiến sĩ | Mỗi chương một khung (8 khung). Chỉ có thuật ngữ, điểm dễ nhầm và liên hệ với mạch trước, không có ý kiến |
| Chỉ mục tri thức · gói | `#kg`, `#export` — 79 nút · 129 quan hệ · 28 tài liệu |

## Tệp

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `src/index.src.html` | Bản nội dung gốc (trước khi gắn chỉ mục tri thức) |
| `tools/build_kg.py` | Tạo `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Bản gốc → chèn hình → lắp chỉ mục tri thức → kiểm tra |
| `kg/check_report.md` | Kết quả kiểm tra (0 lỗi) |
| `kg/registry_additions.json` | 56 ID mới cần thêm vào `KG_00_registry.json` |
| `docs/image_spec.md` | Chỉ dẫn tạo bố cục hình minh họa của Tiến sĩ và hình cần có (cảnh bìa, vẻ mặt nghiêm túc) |

Dựng lại: đặt kho `ahnboat_lab_explainer` cạnh thư mục này rồi chạy `sh tools/build.sh`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 为什么是现在谈本体——实验室报告（动向）

随着 AI 智能体增多，一个有 30 多年历史的概念——本体——重新受到关注，本报告以发布资料、标准和数字进行梳理。**基准时点 2026 年 11 月 13 日。** 不包含作者的意见或预测。

网站：https://adminmrobo.github.io/ontology_trend_report/index.zh.html

## 语言

本系列有韩语原版和 6 个外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 章 | 内容 |
|---|---|
| 1 概览 | 发生了什么 · 何时 · 谁 · 有何变化 |
| 2 引言 | 博士的问候以及本报告要回答的三个问题 |
| 3 发生了什么 | 2025-09 ~ 2026-11 发布时间线 12 项 |
| 4 背景 | 本体的含义、里程碑，以及“为什么是现在”的说明 |
| 5 数字看趋势 | Gartner 2027 年预测、Palantir 季度收入（图 5-1）、Google 知识图谱规模 |
| 6 反应与争论 | 立场 A（先行建设）· 立场 B（从小处着手） |
| 7 尚不清楚的内容 | 尚未确认的事项以及接下来需要关注的日程 |
| 8~10 | 结语（后续日程）、术语解释、28 项出处（访问日期 2026-11-13） |
| 博士的备注 | 每章一个提示框（共 8 个）。仅提供术语、易混淆之处以及与前文的联系，不含意见 |
| 知识索引 · 文献包 | `#kg`、`#export` — 节点 79 · 关系 129 · 文献 28 |

## 文件

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单一文件，外部请求仅一个字体） |
| `src/index.src.html` | 正文原稿（嵌入知识索引之前） |
| `tools/build_kg.py` | 生成 `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | 原稿 → 插入图示 → 组装知识索引 → 检查 |
| `kg/check_report.md` | 检查结果（错误 0） |
| `kg/registry_additions.json` | 需要添加到 `KG_00_registry.json` 的新 ID 共 56 个 |
| `docs/image_spec.md` | 博士的图示位置及待制作图片（封面场景、认真表情）的生成指令 |

重新生成：将 `ahnboat_lab_explainer` 仓库放在同一目录下，执行 `sh tools/build.sh`。

撰文 · 安相善（M-Robo 公司 CEO）

---

<a id="en"></a>

# Why ontology now — lab report (trends)

A report summarizing, through announcements, standards, and figures, why ontology, a concept more than 30 years old, is drawing renewed attention as AI agents spread. **Reference date: November 13, 2026.** It contains no author opinions or forecasts.

Site: https://adminmrobo.github.io/ontology_trend_report/index.en.html

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Content |
|---|---|
| 1 At a glance | What happened · when · who · what changes |
| 2 Introduction | The Doctor's greeting and three questions this report answers |
| 3 What happened | Announcement timeline of 12 events, 2025-09 to 2026-11 |
| 4 Background | What ontology means, milestones, and an explanation of "why now" |
| 5 Looking at the numbers | Gartner's 2027 forecast, Palantir quarterly revenue (Figure 5-1), Google knowledge graph scale |
| 6 Reactions and debates | Position A (build the foundation first) · Position B (start narrow) |
| 7 What we don't know yet | Unconfirmed points and the next schedule to watch |
| 8~10 | Closing note (next schedule), glossary, 28 sources (accessed 2026-11-13) |
| The Doctor's note | One box per chapter (8 total). Terms, easy-to-confuse points, and links to earlier threads only; no opinions. |
| Knowledge index · package | `#kg`, `#export` — 79 nodes · 129 relations · 28 documents |

## Files

| Path | Content |
|---|---|
| `index.html` | Finished page (single file; one external request for a font) |
| `src/index.src.html` | Body source (before the knowledge index is attached) |
| `tools/build_kg.py` | Generates `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Source → insert figures → assemble knowledge index → check |
| `kg/check_report.md` | Check result (0 errors) |
| `kg/registry_additions.json` | 56 new IDs to add to `KG_00_registry.json` |
| `docs/image_spec.md` | Figure placement for the Doctor and generation instructions for the needed figures (cover scene, serious expression) |

To rebuild: place the `ahnboat_lab_explainer` repository in the same folder next to this one, then run `sh tools/build.sh`.

Written by Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 为什么是现在谈本体——实验室报告（动向）

随着 AI 智能体增多，一个有 30 多年历史的概念——本体——重新受到关注，本报告以发布资料、标准和数字进行梳理。**基准时点 2026 年 11 月 13 日。** 不包含作者的意见或预测。

网站：https://adminmrobo.github.io/ontology_trend_report/index.zh.html

## 语言

本系列有韩语原版和 6 个外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 章 | 内容 |
|---|---|
| 1 概览 | 发生了什么 · 何时 · 谁 · 有何变化 |
| 2 引言 | 博士的问候以及本报告要回答的三个问题 |
| 3 发生了什么 | 2025-09 ~ 2026-11 发布时间线 12 项 |
| 4 背景 | 本体的含义、里程碑，以及“为什么是现在”的说明 |
| 5 数字看趋势 | Gartner 2027 年预测、Palantir 季度收入（图 5-1）、Google 知识图谱规模 |
| 6 反应与争论 | 立场 A（先行建设）· 立场 B（从小处着手） |
| 7 尚不清楚的内容 | 尚未确认的事项以及接下来需要关注的日程 |
| 8~10 | 结语（后续日程）、术语解释、28 项出处（访问日期 2026-11-13） |
| 博士的备注 | 每章一个提示框（共 8 个）。仅提供术语、易混淆之处以及与前文的联系，不含意见 |
| 知识索引 · 文献包 | `#kg`、`#export` — 节点 79 · 关系 129 · 文献 28 |

## 文件

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单一文件，外部请求仅一个字体） |
| `src/index.src.html` | 正文原稿（嵌入知识索引之前） |
| `tools/build_kg.py` | 生成 `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | 原稿 → 插入图示 → 组装知识索引 → 检查 |
| `kg/check_report.md` | 检查结果（错误 0） |
| `kg/registry_additions.json` | 需要添加到 `KG_00_registry.json` 的新 ID 共 56 个 |
| `docs/image_spec.md` | 博士的图示位置及待制作图片（封面场景、认真表情）的生成指令 |

重新生成：将 `ahnboat_lab_explainer` 仓库放在同一目录下，执行 `sh tools/build.sh`。

撰文 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# なぜ今オントロジーなのか — 研究室レポート（動向）

AIエージェントが増える中で、30年以上前の概念であるオントロジーが再び注目されている現象を、発表・標準・数字で整理したレポートです。**基準時点 2026年11月13日。** 著者の意見や見通しは含みません。

サイト：https://adminmrobo.github.io/ontology_trend_report/index.ja.html

## 言語

このシリーズは、韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 章 | 内容 |
|---|---|
| 1 ひと目で見る | 何が・いつ・誰が・何が変わるか |
| 2 はじめに | 博士の挨拶と、このレポートが答える3つの問い |
| 3 何が起きたか | 2025-09〜2026-11 の発表タイムライン12件 |
| 4 背景 | オントロジーの意味、マイルストーン、「なぜ今」の説明 |
| 5 数字で見る | Gartnerの2027年予測、Palantirの四半期売上（図5-1）、Google知識グラフの規模 |
| 6 反応と論点 | 立場A（先に整える）・立場B（小さく始める） |
| 7 まだわかっていないこと | 未確認のことと、次に見るべき日程 |
| 8~10 | むすび（次に見る日程）、用語解説、出典28件（アクセス日 2026-11-13） |
| 博士のメモ | 章ごとに一つの箱（8つ）。用語・紛らわしい点・前の流れとのつながりだけで、意見は含みません |
| 知識索引 · パッケージ | `#kg`、`#export` — ノード 79 · 関係 129 · 文献 28 |

## ファイル

| 経路 | 内容 |
|---|---|
| `index.html` | 完成ページ（一つのファイル、外部リクエストはフォント一つ） |
| `src/index.src.html` | 本文の原本（知識索引を付ける前） |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` を生成 |
| `tools/build.sh` | 原本 → 図の差し込み → 知識索引の組み立て → 点検 |
| `kg/check_report.md` | 点検結果（エラー 0） |
| `kg/registry_additions.json` | `KG_00_registry.json` に追加する新しいID 56件 |
| `docs/image_spec.md` | 博士の図の配置と、受け取る図（表紙の場面、真剣な表情）の生成指示文 |

作り直し：`ahnboat_lab_explainer` リポジトリを同じフォルダの隣に置いて `sh tools/build.sh`。

執筆 · 安商善（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Nega endi ontologiya — tadqiqot hisoboti (trend)

AI agentlar koʻpaygani sari 30 yildan ortiq yoshdagi ontologiya tushunchasi yana diqqat markaziga chiqmoqda. Bu hisobot e’lonlar, standartlar va raqamlar asosida tuzilgan. **Holat sanasi: 2026-yil 13-noyabr.** Muallifning fikri yoki bashorati kiritilmagan.

Sayt: https://adminmrobo.github.io/ontology_trend_report/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys sahifasiga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma

| bob | Mazmun |
|---|---|
| 1 Bir qarashda | nima bo'ldi · qachon · kim · nima o'zgardi |
| 2 Kirish | Doktorning salomi va hisobot javob beradigan uchta savol |
| 3 Nima bo'ldi | 2025-09 ~ 2026-11 e'lonlari vaqt jadvali, 12 ta |
| 4 Fon | Ontologiyaning ta'rifi, bosqichlar va "nega endi" haqida |
| 5 Raqamlarda | Gartnerning 2027 yil prognozi, Palantirning choraklik daromadi (rasm 5-1), Google bilim grafigi hajmi |
| 6 Munosabat va bahs | A pozitsiya (avval tayyorlanadi) · B pozitsiya (tordan boshlanadi) |
| 7 Hali noma'lum | Tasdiqlanmagan masalalar va keyingi kuzatiladigan muddatlar |
| 8~10 | Xulosa (keyingi kuzatuv muddatlari), atamalar izohi, 28 ta manba (kirish sanasi 2026-11-13) |
| Doktorning eslatmasi | Har bob uchun bitta quti (8 ta). Atamalar, chalkashtiradigan joylar va oldingi oqim bilan bog'liqlik, fikr yo'q |
| Bilimlar indeksi · to'plam | `#kg`, `#export` — tugun 79 · munosabat 129 · manba 28 |

## Fayllar

| Yo'l | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi so'rov faqat shrift uchun) |
| `src/index.src.html` | Asl matn (bilimlar indeksi qo'shilishidan oldin) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` yaratildi |
| `tools/build.sh` | Asl matn → rasm joylash → bilimlar indeksini yig'ish → tekshiruv |
| `kg/check_report.md` | Tekshiruv natijasi (xatolar 0) |
| `kg/registry_additions.json` | `KG_00_registry.json` ga qo'shiladigan 56 ta yangi ID |
| `docs/image_spec.md` | Doktor rasmlarini joylash va olinadigan rasmlar (muqova sahnasi, jiddiy ifoda) uchun yaratish ko'rsatmasi |

Qayta yaratish: `ahnboat_lab_explainer` omborini yonma-yon papkaga qo'yib, `sh tools/build.sh` ni ishga tushiring.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Почему онтология сейчас — лабораторный обзор (тренды)

Обзор о том, почему онтология — концепция старше 30 лет — снова привлекает внимание по мере роста числа ИИ-агентов, по анонсам, стандартам и цифрам. **Дата отсчёта 13 ноября 2026 г.** Мнения и прогнозы автора не включены.

Сайт: https://adminmrobo.github.io/ontology_trend_report/index.ru.html

## Язык

Этот цикл доступен в оригинале на корейском и в шести зарубежных версиях.

- Выбор: в верхнем меню выберите язык в поле 🌐 или используйте баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Глава | Содержание |
|---|---|
| 1 Обзор в одном взгляде | что произошло · когда · кто · что меняется |
| 2 Введение | Приветствие Доктора и три вопроса, на которые отвечает обзор |
| 3 Что произошло | Хронология публикаций 2025-09 ~ 2026-11: 12 записей |
| 4 Предыстория | Определение онтологии, вехи и объяснение «почему сейчас» |
| 5 Цифры | Прогноз Gartner на 2027 г., квартальная выручка Palantir (рис. 5-1), масштаб графа знаний Google |
| 6 Реакции и спорные вопросы | Позиция A (сначала построить основу) · позиция B (начать с узкой задачи) |
| 7 Что пока неизвестно | Что не подтверждено и какие сроки ждать дальше |
| 8~10 | Заключение (что ждать дальше), пояснение терминов, 28 источников (дата обращения 2026-11-13) |
| Заметка доктора | По одной врезке в каждой главе (8 шт.). Только термины, частые путаницы и связь с предыдущим; без мнений |
| Указатель знаний · пакет | `#kg`, `#export` — узлов 79 · связей 129 · документов 28 |

## Файлы

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, внешний запрос — один шрифт) |
| `src/index.src.html` | Исходный текст (до вставки указателя знаний) |
| `tools/build_kg.py` | Создаются `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Исходник → вставка рисунков → сборка указателя → проверка |
| `kg/check_report.md` | Результат проверки (ошибок 0) |
| `kg/registry_additions.json` | 56 новых ID, которые нужно добавить в `KG_00_registry.json` |
| `docs/image_spec.md` | Размещение иллюстраций Доктора и промпты для будущих рисунков (сцена обложки, серьёзное выражение) |

Пересборка: положите репозиторий `ahnboat_lab_explainer` рядом в ту же папку и выполните `sh tools/build.sh`.

Автор · Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Vì sao bây giờ là bản thể học — Báo cáo nghiên cứu (xu hướng)

Báo cáo này tổng hợp bằng công bố, tiêu chuẩn và số liệu về hiện tượng khái niệm bản thể học hơn 30 năm tuổi được chú ý trở lại cùng với sự gia tăng của tác tử AI. **Mốc thời điểm 13 tháng 11 năm 2026.** Không đưa ý kiến hay dự đoán của tác giả.

Trang: https://adminmrobo.github.io/ontology_trend_report/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| chương | Nội dung |
|---|---|
| 1 Tổng quan trong một trang | Chuyện gì xảy ra · khi nào · ai · điều gì thay đổi |
| 2 Mở đầu | Lời chào của Tiến sĩ và ba câu hỏi mà báo cáo trả lời |
| 3 Đã xảy ra chuyện gì | Dòng thời gian 12 công bố từ 2025-09 đến 2026-11 |
| 4 Bối cảnh | Định nghĩa bản thể học, các cột mốc và giải thích "vì sao bây giờ" |
| 5 Nhìn bằng số liệu | Dự báo Gartner 2027, doanh thu quý của Palantir (hình 5-1), quy mô đồ thị tri thức của Google |
| 6 Phản ứng và tranh luận | Lập trường A (chuẩn bị trước) · lập trường B (bắt đầu hẹp) |
| 7 Điều chưa biết | Điều chưa xác nhận và lịch trình cần theo dõi tiếp |
| 8~10 | Lời kết (lịch trình tiếp theo), chú giải thuật ngữ, 28 nguồn (truy cập 2026-11-13) |
| Ghi chú của Tiến sĩ | Mỗi chương một khung (8 khung). Chỉ có thuật ngữ, điểm dễ nhầm và liên hệ với mạch trước, không có ý kiến |
| Chỉ mục tri thức · gói | `#kg`, `#export` — 79 nút · 129 quan hệ · 28 tài liệu |

## Tệp

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `src/index.src.html` | Bản nội dung gốc (trước khi gắn chỉ mục tri thức) |
| `tools/build_kg.py` | Tạo `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Bản gốc → chèn hình → lắp chỉ mục tri thức → kiểm tra |
| `kg/check_report.md` | Kết quả kiểm tra (0 lỗi) |
| `kg/registry_additions.json` | 56 ID mới cần thêm vào `KG_00_registry.json` |
| `docs/image_spec.md` | Chỉ dẫn tạo bố cục hình minh họa của Tiến sĩ và hình cần có (cảnh bìa, vẻ mặt nghiêm túc) |

Dựng lại: đặt kho `ahnboat_lab_explainer` cạnh thư mục này rồi chạy `sh tools/build.sh`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# なぜ今オントロジーなのか — 研究室レポート（動向）

AIエージェントが増える中で、30年以上前の概念であるオントロジーが再び注目されている現象を、発表・標準・数字で整理したレポートです。**基準時点 2026年11月13日。** 著者の意見や見通しは含みません。

サイト：https://adminmrobo.github.io/ontology_trend_report/index.ja.html

## 言語

このシリーズは、韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 章 | 内容 |
|---|---|
| 1 ひと目で見る | 何が・いつ・誰が・何が変わるか |
| 2 はじめに | 博士の挨拶と、このレポートが答える3つの問い |
| 3 何が起きたか | 2025-09〜2026-11 の発表タイムライン12件 |
| 4 背景 | オントロジーの意味、マイルストーン、「なぜ今」の説明 |
| 5 数字で見る | Gartnerの2027年予測、Palantirの四半期売上（図5-1）、Google知識グラフの規模 |
| 6 反応と論点 | 立場A（先に整える）・立場B（小さく始める） |
| 7 まだわかっていないこと | 未確認のことと、次に見るべき日程 |
| 8~10 | むすび（次に見る日程）、用語解説、出典28件（アクセス日 2026-11-13） |
| 博士のメモ | 章ごとに一つの箱（8つ）。用語・紛らわしい点・前の流れとのつながりだけで、意見は含みません |
| 知識索引 · パッケージ | `#kg`、`#export` — ノード 79 · 関係 129 · 文献 28 |

## ファイル

| 経路 | 内容 |
|---|---|
| `index.html` | 完成ページ（一つのファイル、外部リクエストはフォント一つ） |
| `src/index.src.html` | 本文の原本（知識索引を付ける前） |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` を生成 |
| `tools/build.sh` | 原本 → 図の差し込み → 知識索引の組み立て → 点検 |
| `kg/check_report.md` | 点検結果（エラー 0） |
| `kg/registry_additions.json` | `KG_00_registry.json` に追加する新しいID 56件 |
| `docs/image_spec.md` | 博士の図の配置と、受け取る図（表紙の場面、真剣な表情）の生成指示文 |

作り直し：`ahnboat_lab_explainer` リポジトリを同じフォルダの隣に置いて `sh tools/build.sh`。

執筆 · 安商善（株式会社M-Robo 代表）

---

<a id="en"></a>

# Why ontology now — lab report (trends)

A report summarizing, through announcements, standards, and figures, why ontology, a concept more than 30 years old, is drawing renewed attention as AI agents spread. **Reference date: November 13, 2026.** It contains no author opinions or forecasts.

Site: https://adminmrobo.github.io/ontology_trend_report/index.en.html

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Content |
|---|---|
| 1 At a glance | What happened · when · who · what changes |
| 2 Introduction | The Doctor's greeting and three questions this report answers |
| 3 What happened | Announcement timeline of 12 events, 2025-09 to 2026-11 |
| 4 Background | What ontology means, milestones, and an explanation of "why now" |
| 5 Looking at the numbers | Gartner's 2027 forecast, Palantir quarterly revenue (Figure 5-1), Google knowledge graph scale |
| 6 Reactions and debates | Position A (build the foundation first) · Position B (start narrow) |
| 7 What we don't know yet | Unconfirmed points and the next schedule to watch |
| 8~10 | Closing note (next schedule), glossary, 28 sources (accessed 2026-11-13) |
| The Doctor's note | One box per chapter (8 total). Terms, easy-to-confuse points, and links to earlier threads only; no opinions. |
| Knowledge index · package | `#kg`, `#export` — 79 nodes · 129 relations · 28 documents |

## Files

| Path | Content |
|---|---|
| `index.html` | Finished page (single file; one external request for a font) |
| `src/index.src.html` | Body source (before the knowledge index is attached) |
| `tools/build_kg.py` | Generates `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Source → insert figures → assemble knowledge index → check |
| `kg/check_report.md` | Check result (0 errors) |
| `kg/registry_additions.json` | 56 new IDs to add to `KG_00_registry.json` |
| `docs/image_spec.md` | Figure placement for the Doctor and generation instructions for the needed figures (cover scene, serious expression) |

To rebuild: place the `ahnboat_lab_explainer` repository in the same folder next to this one, then run `sh tools/build.sh`.

Written by Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 为什么是现在谈本体——实验室报告（动向）

随着 AI 智能体增多，一个有 30 多年历史的概念——本体——重新受到关注，本报告以发布资料、标准和数字进行梳理。**基准时点 2026 年 11 月 13 日。** 不包含作者的意见或预测。

网站：https://adminmrobo.github.io/ontology_trend_report/index.zh.html

## 语言

本系列有韩语原版和 6 个外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 章 | 内容 |
|---|---|
| 1 概览 | 发生了什么 · 何时 · 谁 · 有何变化 |
| 2 引言 | 博士的问候以及本报告要回答的三个问题 |
| 3 发生了什么 | 2025-09 ~ 2026-11 发布时间线 12 项 |
| 4 背景 | 本体的含义、里程碑，以及“为什么是现在”的说明 |
| 5 数字看趋势 | Gartner 2027 年预测、Palantir 季度收入（图 5-1）、Google 知识图谱规模 |
| 6 反应与争论 | 立场 A（先行建设）· 立场 B（从小处着手） |
| 7 尚不清楚的内容 | 尚未确认的事项以及接下来需要关注的日程 |
| 8~10 | 结语（后续日程）、术语解释、28 项出处（访问日期 2026-11-13） |
| 博士的备注 | 每章一个提示框（共 8 个）。仅提供术语、易混淆之处以及与前文的联系，不含意见 |
| 知识索引 · 文献包 | `#kg`、`#export` — 节点 79 · 关系 129 · 文献 28 |

## 文件

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单一文件，外部请求仅一个字体） |
| `src/index.src.html` | 正文原稿（嵌入知识索引之前） |
| `tools/build_kg.py` | 生成 `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | 原稿 → 插入图示 → 组装知识索引 → 检查 |
| `kg/check_report.md` | 检查结果（错误 0） |
| `kg/registry_additions.json` | 需要添加到 `KG_00_registry.json` 的新 ID 共 56 个 |
| `docs/image_spec.md` | 博士的图示位置及待制作图片（封面场景、认真表情）的生成指令 |

重新生成：将 `ahnboat_lab_explainer` 仓库放在同一目录下，执行 `sh tools/build.sh`。

撰文 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# なぜ今オントロジーなのか — 研究室レポート（動向）

AIエージェントが増える中で、30年以上前の概念であるオントロジーが再び注目されている現象を、発表・標準・数字で整理したレポートです。**基準時点 2026年11月13日。** 著者の意見や見通しは含みません。

サイト：https://adminmrobo.github.io/ontology_trend_report/index.ja.html

## 言語

このシリーズは、韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 章 | 内容 |
|---|---|
| 1 ひと目で見る | 何が・いつ・誰が・何が変わるか |
| 2 はじめに | 博士の挨拶と、このレポートが答える3つの問い |
| 3 何が起きたか | 2025-09〜2026-11 の発表タイムライン12件 |
| 4 背景 | オントロジーの意味、マイルストーン、「なぜ今」の説明 |
| 5 数字で見る | Gartnerの2027年予測、Palantirの四半期売上（図5-1）、Google知識グラフの規模 |
| 6 反応と論点 | 立場A（先に整える）・立場B（小さく始める） |
| 7 まだわかっていないこと | 未確認のことと、次に見るべき日程 |
| 8~10 | むすび（次に見る日程）、用語解説、出典28件（アクセス日 2026-11-13） |
| 博士のメモ | 章ごとに一つの箱（8つ）。用語・紛らわしい点・前の流れとのつながりだけで、意見は含みません |
| 知識索引 · パッケージ | `#kg`、`#export` — ノード 79 · 関係 129 · 文献 28 |

## ファイル

| 経路 | 内容 |
|---|---|
| `index.html` | 完成ページ（一つのファイル、外部リクエストはフォント一つ） |
| `src/index.src.html` | 本文の原本（知識索引を付ける前） |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` を生成 |
| `tools/build.sh` | 原本 → 図の差し込み → 知識索引の組み立て → 点検 |
| `kg/check_report.md` | 点検結果（エラー 0） |
| `kg/registry_additions.json` | `KG_00_registry.json` に追加する新しいID 56件 |
| `docs/image_spec.md` | 博士の図の配置と、受け取る図（表紙の場面、真剣な表情）の生成指示文 |

作り直し：`ahnboat_lab_explainer` リポジトリを同じフォルダの隣に置いて `sh tools/build.sh`。

執筆 · 安商善（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Nega endi ontologiya — tadqiqot hisoboti (trend)

AI agentlar koʻpaygani sari 30 yildan ortiq yoshdagi ontologiya tushunchasi yana diqqat markaziga chiqmoqda. Bu hisobot e’lonlar, standartlar va raqamlar asosida tuzilgan. **Holat sanasi: 2026-yil 13-noyabr.** Muallifning fikri yoki bashorati kiritilmagan.

Sayt: https://adminmrobo.github.io/ontology_trend_report/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys sahifasiga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma

| bob | Mazmun |
|---|---|
| 1 Bir qarashda | nima bo'ldi · qachon · kim · nima o'zgardi |
| 2 Kirish | Doktorning salomi va hisobot javob beradigan uchta savol |
| 3 Nima bo'ldi | 2025-09 ~ 2026-11 e'lonlari vaqt jadvali, 12 ta |
| 4 Fon | Ontologiyaning ta'rifi, bosqichlar va "nega endi" haqida |
| 5 Raqamlarda | Gartnerning 2027 yil prognozi, Palantirning choraklik daromadi (rasm 5-1), Google bilim grafigi hajmi |
| 6 Munosabat va bahs | A pozitsiya (avval tayyorlanadi) · B pozitsiya (tordan boshlanadi) |
| 7 Hali noma'lum | Tasdiqlanmagan masalalar va keyingi kuzatiladigan muddatlar |
| 8~10 | Xulosa (keyingi kuzatuv muddatlari), atamalar izohi, 28 ta manba (kirish sanasi 2026-11-13) |
| Doktorning eslatmasi | Har bob uchun bitta quti (8 ta). Atamalar, chalkashtiradigan joylar va oldingi oqim bilan bog'liqlik, fikr yo'q |
| Bilimlar indeksi · to'plam | `#kg`, `#export` — tugun 79 · munosabat 129 · manba 28 |

## Fayllar

| Yo'l | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi so'rov faqat shrift uchun) |
| `src/index.src.html` | Asl matn (bilimlar indeksi qo'shilishidan oldin) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` yaratildi |
| `tools/build.sh` | Asl matn → rasm joylash → bilimlar indeksini yig'ish → tekshiruv |
| `kg/check_report.md` | Tekshiruv natijasi (xatolar 0) |
| `kg/registry_additions.json` | `KG_00_registry.json` ga qo'shiladigan 56 ta yangi ID |
| `docs/image_spec.md` | Doktor rasmlarini joylash va olinadigan rasmlar (muqova sahnasi, jiddiy ifoda) uchun yaratish ko'rsatmasi |

Qayta yaratish: `ahnboat_lab_explainer` omborini yonma-yon papkaga qo'yib, `sh tools/build.sh` ni ishga tushiring.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Почему онтология сейчас — лабораторный обзор (тренды)

Обзор о том, почему онтология — концепция старше 30 лет — снова привлекает внимание по мере роста числа ИИ-агентов, по анонсам, стандартам и цифрам. **Дата отсчёта 13 ноября 2026 г.** Мнения и прогнозы автора не включены.

Сайт: https://adminmrobo.github.io/ontology_trend_report/index.ru.html

## Язык

Этот цикл доступен в оригинале на корейском и в шести зарубежных версиях.

- Выбор: в верхнем меню выберите язык в поле 🌐 или используйте баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Глава | Содержание |
|---|---|
| 1 Обзор в одном взгляде | что произошло · когда · кто · что меняется |
| 2 Введение | Приветствие Доктора и три вопроса, на которые отвечает обзор |
| 3 Что произошло | Хронология публикаций 2025-09 ~ 2026-11: 12 записей |
| 4 Предыстория | Определение онтологии, вехи и объяснение «почему сейчас» |
| 5 Цифры | Прогноз Gartner на 2027 г., квартальная выручка Palantir (рис. 5-1), масштаб графа знаний Google |
| 6 Реакции и спорные вопросы | Позиция A (сначала построить основу) · позиция B (начать с узкой задачи) |
| 7 Что пока неизвестно | Что не подтверждено и какие сроки ждать дальше |
| 8~10 | Заключение (что ждать дальше), пояснение терминов, 28 источников (дата обращения 2026-11-13) |
| Заметка доктора | По одной врезке в каждой главе (8 шт.). Только термины, частые путаницы и связь с предыдущим; без мнений |
| Указатель знаний · пакет | `#kg`, `#export` — узлов 79 · связей 129 · документов 28 |

## Файлы

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, внешний запрос — один шрифт) |
| `src/index.src.html` | Исходный текст (до вставки указателя знаний) |
| `tools/build_kg.py` | Создаются `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Исходник → вставка рисунков → сборка указателя → проверка |
| `kg/check_report.md` | Результат проверки (ошибок 0) |
| `kg/registry_additions.json` | 56 новых ID, которые нужно добавить в `KG_00_registry.json` |
| `docs/image_spec.md` | Размещение иллюстраций Доктора и промпты для будущих рисунков (сцена обложки, серьёзное выражение) |

Пересборка: положите репозиторий `ahnboat_lab_explainer` рядом в ту же папку и выполните `sh tools/build.sh`.

Автор · Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Vì sao bây giờ là bản thể học — Báo cáo nghiên cứu (xu hướng)

Báo cáo này tổng hợp bằng công bố, tiêu chuẩn và số liệu về hiện tượng khái niệm bản thể học hơn 30 năm tuổi được chú ý trở lại cùng với sự gia tăng của tác tử AI. **Mốc thời điểm 13 tháng 11 năm 2026.** Không đưa ý kiến hay dự đoán của tác giả.

Trang: https://adminmrobo.github.io/ontology_trend_report/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| chương | Nội dung |
|---|---|
| 1 Tổng quan trong một trang | Chuyện gì xảy ra · khi nào · ai · điều gì thay đổi |
| 2 Mở đầu | Lời chào của Tiến sĩ và ba câu hỏi mà báo cáo trả lời |
| 3 Đã xảy ra chuyện gì | Dòng thời gian 12 công bố từ 2025-09 đến 2026-11 |
| 4 Bối cảnh | Định nghĩa bản thể học, các cột mốc và giải thích "vì sao bây giờ" |
| 5 Nhìn bằng số liệu | Dự báo Gartner 2027, doanh thu quý của Palantir (hình 5-1), quy mô đồ thị tri thức của Google |
| 6 Phản ứng và tranh luận | Lập trường A (chuẩn bị trước) · lập trường B (bắt đầu hẹp) |
| 7 Điều chưa biết | Điều chưa xác nhận và lịch trình cần theo dõi tiếp |
| 8~10 | Lời kết (lịch trình tiếp theo), chú giải thuật ngữ, 28 nguồn (truy cập 2026-11-13) |
| Ghi chú của Tiến sĩ | Mỗi chương một khung (8 khung). Chỉ có thuật ngữ, điểm dễ nhầm và liên hệ với mạch trước, không có ý kiến |
| Chỉ mục tri thức · gói | `#kg`, `#export` — 79 nút · 129 quan hệ · 28 tài liệu |

## Tệp

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `src/index.src.html` | Bản nội dung gốc (trước khi gắn chỉ mục tri thức) |
| `tools/build_kg.py` | Tạo `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Bản gốc → chèn hình → lắp chỉ mục tri thức → kiểm tra |
| `kg/check_report.md` | Kết quả kiểm tra (0 lỗi) |
| `kg/registry_additions.json` | 56 ID mới cần thêm vào `KG_00_registry.json` |
| `docs/image_spec.md` | Chỉ dẫn tạo bố cục hình minh họa của Tiến sĩ và hình cần có (cảnh bìa, vẻ mặt nghiêm túc) |

Dựng lại: đặt kho `ahnboat_lab_explainer` cạnh thư mục này rồi chạy `sh tools/build.sh`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Nega endi ontologiya — tadqiqot hisoboti (trend)

AI agentlari koʻpayishi bilan 30 yildan oshiq tushuncha boʻlgan ontologiya yana diqqat markaziga chiqmoqda. Bu hisobot eʼlonlar, standartlar va raqamlarga asoslangan. **Holat sanasi 2026-yil 13-noyabr.** Muallifning fikri yoki prognozlari kiritilmagan.

Sayt: https://adminmrobo.github.io/ontology_trend_report/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys sahifasiga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma

| bob | Mazmun |
|---|---|
| 1 Bir qarashda | nima bo'ldi · qachon · kim · nima o'zgardi |
| 2 Kirish | Doktorning salomi va hisobot javob beradigan uchta savol |
| 3 Nima bo'ldi | 2025-09 ~ 2026-11 e'lonlari vaqt jadvali, 12 ta |
| 4 Fon | Ontologiyaning ta'rifi, bosqichlar va "nega endi" haqida |
| 5 Raqamlarda | Gartnerning 2027 yil prognozi, Palantirning choraklik daromadi (rasm 5-1), Google bilim grafigi hajmi |
| 6 Munosabat va bahs | A pozitsiya (avval tayyorlanadi) · B pozitsiya (tordan boshlanadi) |
| 7 Hali noma'lum | Tasdiqlanmagan masalalar va keyingi kuzatiladigan muddatlar |
| 8~10 | Xulosa (keyingi kuzatuv muddatlari), atamalar izohi, 28 ta manba (kirish sanasi 2026-11-13) |
| Doktorning eslatmasi | Har bob uchun bitta quti (8 ta). Atamalar, chalkashtiradigan joylar va oldingi oqim bilan bog'liqlik, fikr yo'q |
| Bilimlar indeksi · to'plam | `#kg`, `#export` — tugun 79 · munosabat 129 · manba 28 |

## Fayllar

| Yo'l | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi so'rov faqat shrift uchun) |
| `src/index.src.html` | Asl matn (bilimlar indeksi qo'shilishidan oldin) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` yaratildi |
| `tools/build.sh` | Asl matn → rasm joylash → bilimlar indeksini yig'ish → tekshiruv |
| `kg/check_report.md` | Tekshiruv natijasi (xatolar 0) |
| `kg/registry_additions.json` | `KG_00_registry.json` ga qo'shiladigan 56 ta yangi ID |
| `docs/image_spec.md` | Doktor rasmlarini joylash va olinadigan rasmlar (muqova sahnasi, jiddiy ifoda) uchun yaratish ko'rsatmasi |

Qayta yaratish: `ahnboat_lab_explainer` omborini yonma-yon papkaga qo'yib, `sh tools/build.sh` ni ishga tushiring.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="en"></a>

# Why ontology now — lab report (trends)

A report summarizing, through announcements, standards, and figures, why ontology, a concept more than 30 years old, is drawing renewed attention as AI agents spread. **Reference date: November 13, 2026.** It contains no author opinions or forecasts.

Site: https://adminmrobo.github.io/ontology_trend_report/index.en.html

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Content |
|---|---|
| 1 At a glance | What happened · when · who · what changes |
| 2 Introduction | The Doctor's greeting and three questions this report answers |
| 3 What happened | Announcement timeline of 12 events, 2025-09 to 2026-11 |
| 4 Background | What ontology means, milestones, and an explanation of "why now" |
| 5 Looking at the numbers | Gartner's 2027 forecast, Palantir quarterly revenue (Figure 5-1), Google knowledge graph scale |
| 6 Reactions and debates | Position A (build the foundation first) · Position B (start narrow) |
| 7 What we don't know yet | Unconfirmed points and the next schedule to watch |
| 8~10 | Closing note (next schedule), glossary, 28 sources (accessed 2026-11-13) |
| The Doctor's note | One box per chapter (8 total). Terms, easy-to-confuse points, and links to earlier threads only; no opinions. |
| Knowledge index · package | `#kg`, `#export` — 79 nodes · 129 relations · 28 documents |

## Files

| Path | Content |
|---|---|
| `index.html` | Finished page (single file; one external request for a font) |
| `src/index.src.html` | Body source (before the knowledge index is attached) |
| `tools/build_kg.py` | Generates `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Source → insert figures → assemble knowledge index → check |
| `kg/check_report.md` | Check result (0 errors) |
| `kg/registry_additions.json` | 56 new IDs to add to `KG_00_registry.json` |
| `docs/image_spec.md` | Figure placement for the Doctor and generation instructions for the needed figures (cover scene, serious expression) |

To rebuild: place the `ahnboat_lab_explainer` repository in the same folder next to this one, then run `sh tools/build.sh`.

Written by Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 为什么是现在谈本体——实验室报告（动向）

随着 AI 智能体增多，一个有 30 多年历史的概念——本体——重新受到关注，本报告以发布资料、标准和数字进行梳理。**基准时点 2026 年 11 月 13 日。** 不包含作者的意见或预测。

网站：https://adminmrobo.github.io/ontology_trend_report/index.zh.html

## 语言

本系列有韩语原版和 6 个外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 章 | 内容 |
|---|---|
| 1 概览 | 发生了什么 · 何时 · 谁 · 有何变化 |
| 2 引言 | 博士的问候以及本报告要回答的三个问题 |
| 3 发生了什么 | 2025-09 ~ 2026-11 发布时间线 12 项 |
| 4 背景 | 本体的含义、里程碑，以及“为什么是现在”的说明 |
| 5 数字看趋势 | Gartner 2027 年预测、Palantir 季度收入（图 5-1）、Google 知识图谱规模 |
| 6 反应与争论 | 立场 A（先行建设）· 立场 B（从小处着手） |
| 7 尚不清楚的内容 | 尚未确认的事项以及接下来需要关注的日程 |
| 8~10 | 结语（后续日程）、术语解释、28 项出处（访问日期 2026-11-13） |
| 博士的备注 | 每章一个提示框（共 8 个）。仅提供术语、易混淆之处以及与前文的联系，不含意见 |
| 知识索引 · 文献包 | `#kg`、`#export` — 节点 79 · 关系 129 · 文献 28 |

## 文件

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单一文件，外部请求仅一个字体） |
| `src/index.src.html` | 正文原稿（嵌入知识索引之前） |
| `tools/build_kg.py` | 生成 `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | 原稿 → 插入图示 → 组装知识索引 → 检查 |
| `kg/check_report.md` | 检查结果（错误 0） |
| `kg/registry_additions.json` | 需要添加到 `KG_00_registry.json` 的新 ID 共 56 个 |
| `docs/image_spec.md` | 博士的图示位置及待制作图片（封面场景、认真表情）的生成指令 |

重新生成：将 `ahnboat_lab_explainer` 仓库放在同一目录下，执行 `sh tools/build.sh`。

撰文 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# なぜ今オントロジーなのか — 研究室レポート（動向）

AIエージェントが増える中で、30年以上前の概念であるオントロジーが再び注目されている現象を、発表・標準・数字で整理したレポートです。**基準時点 2026年11月13日。** 著者の意見や見通しは含みません。

サイト：https://adminmrobo.github.io/ontology_trend_report/index.ja.html

## 言語

このシリーズは、韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 章 | 内容 |
|---|---|
| 1 ひと目で見る | 何が・いつ・誰が・何が変わるか |
| 2 はじめに | 博士の挨拶と、このレポートが答える3つの問い |
| 3 何が起きたか | 2025-09〜2026-11 の発表タイムライン12件 |
| 4 背景 | オントロジーの意味、マイルストーン、「なぜ今」の説明 |
| 5 数字で見る | Gartnerの2027年予測、Palantirの四半期売上（図5-1）、Google知識グラフの規模 |
| 6 反応と論点 | 立場A（先に整える）・立場B（小さく始める） |
| 7 まだわかっていないこと | 未確認のことと、次に見るべき日程 |
| 8~10 | むすび（次に見る日程）、用語解説、出典28件（アクセス日 2026-11-13） |
| 博士のメモ | 章ごとに一つの箱（8つ）。用語・紛らわしい点・前の流れとのつながりだけで、意見は含みません |
| 知識索引 · パッケージ | `#kg`、`#export` — ノード 79 · 関係 129 · 文献 28 |

## ファイル

| 経路 | 内容 |
|---|---|
| `index.html` | 完成ページ（一つのファイル、外部リクエストはフォント一つ） |
| `src/index.src.html` | 本文の原本（知識索引を付ける前） |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` を生成 |
| `tools/build.sh` | 原本 → 図の差し込み → 知識索引の組み立て → 点検 |
| `kg/check_report.md` | 点検結果（エラー 0） |
| `kg/registry_additions.json` | `KG_00_registry.json` に追加する新しいID 56件 |
| `docs/image_spec.md` | 博士の図の配置と、受け取る図（表紙の場面、真剣な表情）の生成指示文 |

作り直し：`ahnboat_lab_explainer` リポジトリを同じフォルダの隣に置いて `sh tools/build.sh`。

執筆 · 安商善（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Nega endi ontologiya — tadqiqot hisoboti (trend)

AI agentlar koʻpaygani sari 30 yildan ortiq yoshdagi ontologiya tushunchasi yana diqqat markaziga chiqmoqda. Bu hisobot e’lonlar, standartlar va raqamlar asosida tuzilgan. **Holat sanasi: 2026-yil 13-noyabr.** Muallifning fikri yoki bashorati kiritilmagan.

Sayt: https://adminmrobo.github.io/ontology_trend_report/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys sahifasiga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma

| bob | Mazmun |
|---|---|
| 1 Bir qarashda | nima bo'ldi · qachon · kim · nima o'zgardi |
| 2 Kirish | Doktorning salomi va hisobot javob beradigan uchta savol |
| 3 Nima bo'ldi | 2025-09 ~ 2026-11 e'lonlari vaqt jadvali, 12 ta |
| 4 Fon | Ontologiyaning ta'rifi, bosqichlar va "nega endi" haqida |
| 5 Raqamlarda | Gartnerning 2027 yil prognozi, Palantirning choraklik daromadi (rasm 5-1), Google bilim grafigi hajmi |
| 6 Munosabat va bahs | A pozitsiya (avval tayyorlanadi) · B pozitsiya (tordan boshlanadi) |
| 7 Hali noma'lum | Tasdiqlanmagan masalalar va keyingi kuzatiladigan muddatlar |
| 8~10 | Xulosa (keyingi kuzatuv muddatlari), atamalar izohi, 28 ta manba (kirish sanasi 2026-11-13) |
| Doktorning eslatmasi | Har bob uchun bitta quti (8 ta). Atamalar, chalkashtiradigan joylar va oldingi oqim bilan bog'liqlik, fikr yo'q |
| Bilimlar indeksi · to'plam | `#kg`, `#export` — tugun 79 · munosabat 129 · manba 28 |

## Fayllar

| Yo'l | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi so'rov faqat shrift uchun) |
| `src/index.src.html` | Asl matn (bilimlar indeksi qo'shilishidan oldin) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` yaratildi |
| `tools/build.sh` | Asl matn → rasm joylash → bilimlar indeksini yig'ish → tekshiruv |
| `kg/check_report.md` | Tekshiruv natijasi (xatolar 0) |
| `kg/registry_additions.json` | `KG_00_registry.json` ga qo'shiladigan 56 ta yangi ID |
| `docs/image_spec.md` | Doktor rasmlarini joylash va olinadigan rasmlar (muqova sahnasi, jiddiy ifoda) uchun yaratish ko'rsatmasi |

Qayta yaratish: `ahnboat_lab_explainer` omborini yonma-yon papkaga qo'yib, `sh tools/build.sh` ni ishga tushiring.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Почему онтология сейчас — лабораторный обзор (тренды)

Обзор о том, почему онтология — концепция старше 30 лет — снова привлекает внимание по мере роста числа ИИ-агентов, по анонсам, стандартам и цифрам. **Дата отсчёта 13 ноября 2026 г.** Мнения и прогнозы автора не включены.

Сайт: https://adminmrobo.github.io/ontology_trend_report/index.ru.html

## Язык

Этот цикл доступен в оригинале на корейском и в шести зарубежных версиях.

- Выбор: в верхнем меню выберите язык в поле 🌐 или используйте баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Глава | Содержание |
|---|---|
| 1 Обзор в одном взгляде | что произошло · когда · кто · что меняется |
| 2 Введение | Приветствие Доктора и три вопроса, на которые отвечает обзор |
| 3 Что произошло | Хронология публикаций 2025-09 ~ 2026-11: 12 записей |
| 4 Предыстория | Определение онтологии, вехи и объяснение «почему сейчас» |
| 5 Цифры | Прогноз Gartner на 2027 г., квартальная выручка Palantir (рис. 5-1), масштаб графа знаний Google |
| 6 Реакции и спорные вопросы | Позиция A (сначала построить основу) · позиция B (начать с узкой задачи) |
| 7 Что пока неизвестно | Что не подтверждено и какие сроки ждать дальше |
| 8~10 | Заключение (что ждать дальше), пояснение терминов, 28 источников (дата обращения 2026-11-13) |
| Заметка доктора | По одной врезке в каждой главе (8 шт.). Только термины, частые путаницы и связь с предыдущим; без мнений |
| Указатель знаний · пакет | `#kg`, `#export` — узлов 79 · связей 129 · документов 28 |

## Файлы

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, внешний запрос — один шрифт) |
| `src/index.src.html` | Исходный текст (до вставки указателя знаний) |
| `tools/build_kg.py` | Создаются `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Исходник → вставка рисунков → сборка указателя → проверка |
| `kg/check_report.md` | Результат проверки (ошибок 0) |
| `kg/registry_additions.json` | 56 новых ID, которые нужно добавить в `KG_00_registry.json` |
| `docs/image_spec.md` | Размещение иллюстраций Доктора и промпты для будущих рисунков (сцена обложки, серьёзное выражение) |

Пересборка: положите репозиторий `ahnboat_lab_explainer` рядом в ту же папку и выполните `sh tools/build.sh`.

Автор · Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Vì sao bây giờ là bản thể học — Báo cáo nghiên cứu (xu hướng)

Báo cáo này tổng hợp bằng công bố, tiêu chuẩn và số liệu về hiện tượng khái niệm bản thể học hơn 30 năm tuổi được chú ý trở lại cùng với sự gia tăng của tác tử AI. **Mốc thời điểm 13 tháng 11 năm 2026.** Không đưa ý kiến hay dự đoán của tác giả.

Trang: https://adminmrobo.github.io/ontology_trend_report/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| chương | Nội dung |
|---|---|
| 1 Tổng quan trong một trang | Chuyện gì xảy ra · khi nào · ai · điều gì thay đổi |
| 2 Mở đầu | Lời chào của Tiến sĩ và ba câu hỏi mà báo cáo trả lời |
| 3 Đã xảy ra chuyện gì | Dòng thời gian 12 công bố từ 2025-09 đến 2026-11 |
| 4 Bối cảnh | Định nghĩa bản thể học, các cột mốc và giải thích "vì sao bây giờ" |
| 5 Nhìn bằng số liệu | Dự báo Gartner 2027, doanh thu quý của Palantir (hình 5-1), quy mô đồ thị tri thức của Google |
| 6 Phản ứng và tranh luận | Lập trường A (chuẩn bị trước) · lập trường B (bắt đầu hẹp) |
| 7 Điều chưa biết | Điều chưa xác nhận và lịch trình cần theo dõi tiếp |
| 8~10 | Lời kết (lịch trình tiếp theo), chú giải thuật ngữ, 28 nguồn (truy cập 2026-11-13) |
| Ghi chú của Tiến sĩ | Mỗi chương một khung (8 khung). Chỉ có thuật ngữ, điểm dễ nhầm và liên hệ với mạch trước, không có ý kiến |
| Chỉ mục tri thức · gói | `#kg`, `#export` — 79 nút · 129 quan hệ · 28 tài liệu |

## Tệp

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `src/index.src.html` | Bản nội dung gốc (trước khi gắn chỉ mục tri thức) |
| `tools/build_kg.py` | Tạo `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Bản gốc → chèn hình → lắp chỉ mục tri thức → kiểm tra |
| `kg/check_report.md` | Kết quả kiểm tra (0 lỗi) |
| `kg/registry_additions.json` | 56 ID mới cần thêm vào `KG_00_registry.json` |
| `docs/image_spec.md` | Chỉ dẫn tạo bố cục hình minh họa của Tiến sĩ và hình cần có (cảnh bìa, vẻ mặt nghiêm túc) |

Dựng lại: đặt kho `ahnboat_lab_explainer` cạnh thư mục này rồi chạy `sh tools/build.sh`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Почему онтология сейчас — лабораторный обзор (тренды)

Отчёт о том, почему онтология — концепция старше 30 лет — снова привлекает внимание по мере роста числа ИИ-агентов, на основе анонсов, стандартов и цифр. **Дата среза: 13 ноября 2026 г.** Мнения и прогнозы автора не включены.

Сайт: https://adminmrobo.github.io/ontology_trend_report/index.ru.html

## Язык

Этот цикл доступен в оригинале на корейском и в шести зарубежных версиях.

- Выбор: в верхнем меню выберите язык в поле 🌐 или используйте баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Глава | Содержание |
|---|---|
| 1 Обзор в одном взгляде | что произошло · когда · кто · что меняется |
| 2 Введение | Приветствие Доктора и три вопроса, на которые отвечает обзор |
| 3 Что произошло | Хронология публикаций 2025-09 ~ 2026-11: 12 записей |
| 4 Предыстория | Определение онтологии, вехи и объяснение «почему сейчас» |
| 5 Цифры | Прогноз Gartner на 2027 г., квартальная выручка Palantir (рис. 5-1), масштаб графа знаний Google |
| 6 Реакции и спорные вопросы | Позиция A (сначала построить основу) · позиция B (начать с узкой задачи) |
| 7 Что пока неизвестно | Что не подтверждено и какие сроки ждать дальше |
| 8~10 | Заключение (что ждать дальше), пояснение терминов, 28 источников (дата обращения 2026-11-13) |
| Заметка доктора | По одной врезке в каждой главе (8 шт.). Только термины, частые путаницы и связь с предыдущим; без мнений |
| Указатель знаний · пакет | `#kg`, `#export` — узлов 79 · связей 129 · документов 28 |

## Файлы

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, внешний запрос — один шрифт) |
| `src/index.src.html` | Исходный текст (до вставки указателя знаний) |
| `tools/build_kg.py` | Создаются `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Исходник → вставка рисунков → сборка указателя → проверка |
| `kg/check_report.md` | Результат проверки (ошибок 0) |
| `kg/registry_additions.json` | 56 новых ID, которые нужно добавить в `KG_00_registry.json` |
| `docs/image_spec.md` | Размещение иллюстраций Доктора и промпты для будущих рисунков (сцена обложки, серьёзное выражение) |

Пересборка: положите репозиторий `ahnboat_lab_explainer` рядом в ту же папку и выполните `sh tools/build.sh`.

Автор · Ahn Sangsun (генеральный директор M-Robo)

---

<a id="en"></a>

# Why ontology now — lab report (trends)

A report summarizing, through announcements, standards, and figures, why ontology, a concept more than 30 years old, is drawing renewed attention as AI agents spread. **Reference date: November 13, 2026.** It contains no author opinions or forecasts.

Site: https://adminmrobo.github.io/ontology_trend_report/index.en.html

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Content |
|---|---|
| 1 At a glance | What happened · when · who · what changes |
| 2 Introduction | The Doctor's greeting and three questions this report answers |
| 3 What happened | Announcement timeline of 12 events, 2025-09 to 2026-11 |
| 4 Background | What ontology means, milestones, and an explanation of "why now" |
| 5 Looking at the numbers | Gartner's 2027 forecast, Palantir quarterly revenue (Figure 5-1), Google knowledge graph scale |
| 6 Reactions and debates | Position A (build the foundation first) · Position B (start narrow) |
| 7 What we don't know yet | Unconfirmed points and the next schedule to watch |
| 8~10 | Closing note (next schedule), glossary, 28 sources (accessed 2026-11-13) |
| The Doctor's note | One box per chapter (8 total). Terms, easy-to-confuse points, and links to earlier threads only; no opinions. |
| Knowledge index · package | `#kg`, `#export` — 79 nodes · 129 relations · 28 documents |

## Files

| Path | Content |
|---|---|
| `index.html` | Finished page (single file; one external request for a font) |
| `src/index.src.html` | Body source (before the knowledge index is attached) |
| `tools/build_kg.py` | Generates `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Source → insert figures → assemble knowledge index → check |
| `kg/check_report.md` | Check result (0 errors) |
| `kg/registry_additions.json` | 56 new IDs to add to `KG_00_registry.json` |
| `docs/image_spec.md` | Figure placement for the Doctor and generation instructions for the needed figures (cover scene, serious expression) |

To rebuild: place the `ahnboat_lab_explainer` repository in the same folder next to this one, then run `sh tools/build.sh`.

Written by Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 为什么是现在谈本体——实验室报告（动向）

随着 AI 智能体增多，一个有 30 多年历史的概念——本体——重新受到关注，本报告以发布资料、标准和数字进行梳理。**基准时点 2026 年 11 月 13 日。** 不包含作者的意见或预测。

网站：https://adminmrobo.github.io/ontology_trend_report/index.zh.html

## 语言

本系列有韩语原版和 6 个外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 章 | 内容 |
|---|---|
| 1 概览 | 发生了什么 · 何时 · 谁 · 有何变化 |
| 2 引言 | 博士的问候以及本报告要回答的三个问题 |
| 3 发生了什么 | 2025-09 ~ 2026-11 发布时间线 12 项 |
| 4 背景 | 本体的含义、里程碑，以及“为什么是现在”的说明 |
| 5 数字看趋势 | Gartner 2027 年预测、Palantir 季度收入（图 5-1）、Google 知识图谱规模 |
| 6 反应与争论 | 立场 A（先行建设）· 立场 B（从小处着手） |
| 7 尚不清楚的内容 | 尚未确认的事项以及接下来需要关注的日程 |
| 8~10 | 结语（后续日程）、术语解释、28 项出处（访问日期 2026-11-13） |
| 博士的备注 | 每章一个提示框（共 8 个）。仅提供术语、易混淆之处以及与前文的联系，不含意见 |
| 知识索引 · 文献包 | `#kg`、`#export` — 节点 79 · 关系 129 · 文献 28 |

## 文件

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单一文件，外部请求仅一个字体） |
| `src/index.src.html` | 正文原稿（嵌入知识索引之前） |
| `tools/build_kg.py` | 生成 `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | 原稿 → 插入图示 → 组装知识索引 → 检查 |
| `kg/check_report.md` | 检查结果（错误 0） |
| `kg/registry_additions.json` | 需要添加到 `KG_00_registry.json` 的新 ID 共 56 个 |
| `docs/image_spec.md` | 博士的图示位置及待制作图片（封面场景、认真表情）的生成指令 |

重新生成：将 `ahnboat_lab_explainer` 仓库放在同一目录下，执行 `sh tools/build.sh`。

撰文 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# なぜ今オントロジーなのか — 研究室レポート（動向）

AIエージェントが増える中で、30年以上前の概念であるオントロジーが再び注目されている現象を、発表・標準・数字で整理したレポートです。**基準時点 2026年11月13日。** 著者の意見や見通しは含みません。

サイト：https://adminmrobo.github.io/ontology_trend_report/index.ja.html

## 言語

このシリーズは、韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 章 | 内容 |
|---|---|
| 1 ひと目で見る | 何が・いつ・誰が・何が変わるか |
| 2 はじめに | 博士の挨拶と、このレポートが答える3つの問い |
| 3 何が起きたか | 2025-09〜2026-11 の発表タイムライン12件 |
| 4 背景 | オントロジーの意味、マイルストーン、「なぜ今」の説明 |
| 5 数字で見る | Gartnerの2027年予測、Palantirの四半期売上（図5-1）、Google知識グラフの規模 |
| 6 反応と論点 | 立場A（先に整える）・立場B（小さく始める） |
| 7 まだわかっていないこと | 未確認のことと、次に見るべき日程 |
| 8~10 | むすび（次に見る日程）、用語解説、出典28件（アクセス日 2026-11-13） |
| 博士のメモ | 章ごとに一つの箱（8つ）。用語・紛らわしい点・前の流れとのつながりだけで、意見は含みません |
| 知識索引 · パッケージ | `#kg`、`#export` — ノード 79 · 関係 129 · 文献 28 |

## ファイル

| 経路 | 内容 |
|---|---|
| `index.html` | 完成ページ（一つのファイル、外部リクエストはフォント一つ） |
| `src/index.src.html` | 本文の原本（知識索引を付ける前） |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` を生成 |
| `tools/build.sh` | 原本 → 図の差し込み → 知識索引の組み立て → 点検 |
| `kg/check_report.md` | 点検結果（エラー 0） |
| `kg/registry_additions.json` | `KG_00_registry.json` に追加する新しいID 56件 |
| `docs/image_spec.md` | 博士の図の配置と、受け取る図（表紙の場面、真剣な表情）の生成指示文 |

作り直し：`ahnboat_lab_explainer` リポジトリを同じフォルダの隣に置いて `sh tools/build.sh`。

執筆 · 安商善（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Nega endi ontologiya — tadqiqot hisoboti (trend)

AI agentlar koʻpaygani sari 30 yildan ortiq yoshdagi ontologiya tushunchasi yana diqqat markaziga chiqmoqda. Bu hisobot e’lonlar, standartlar va raqamlar asosida tuzilgan. **Holat sanasi: 2026-yil 13-noyabr.** Muallifning fikri yoki bashorati kiritilmagan.

Sayt: https://adminmrobo.github.io/ontology_trend_report/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys sahifasiga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma

| bob | Mazmun |
|---|---|
| 1 Bir qarashda | nima bo'ldi · qachon · kim · nima o'zgardi |
| 2 Kirish | Doktorning salomi va hisobot javob beradigan uchta savol |
| 3 Nima bo'ldi | 2025-09 ~ 2026-11 e'lonlari vaqt jadvali, 12 ta |
| 4 Fon | Ontologiyaning ta'rifi, bosqichlar va "nega endi" haqida |
| 5 Raqamlarda | Gartnerning 2027 yil prognozi, Palantirning choraklik daromadi (rasm 5-1), Google bilim grafigi hajmi |
| 6 Munosabat va bahs | A pozitsiya (avval tayyorlanadi) · B pozitsiya (tordan boshlanadi) |
| 7 Hali noma'lum | Tasdiqlanmagan masalalar va keyingi kuzatiladigan muddatlar |
| 8~10 | Xulosa (keyingi kuzatuv muddatlari), atamalar izohi, 28 ta manba (kirish sanasi 2026-11-13) |
| Doktorning eslatmasi | Har bob uchun bitta quti (8 ta). Atamalar, chalkashtiradigan joylar va oldingi oqim bilan bog'liqlik, fikr yo'q |
| Bilimlar indeksi · to'plam | `#kg`, `#export` — tugun 79 · munosabat 129 · manba 28 |

## Fayllar

| Yo'l | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi so'rov faqat shrift uchun) |
| `src/index.src.html` | Asl matn (bilimlar indeksi qo'shilishidan oldin) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` yaratildi |
| `tools/build.sh` | Asl matn → rasm joylash → bilimlar indeksini yig'ish → tekshiruv |
| `kg/check_report.md` | Tekshiruv natijasi (xatolar 0) |
| `kg/registry_additions.json` | `KG_00_registry.json` ga qo'shiladigan 56 ta yangi ID |
| `docs/image_spec.md` | Doktor rasmlarini joylash va olinadigan rasmlar (muqova sahnasi, jiddiy ifoda) uchun yaratish ko'rsatmasi |

Qayta yaratish: `ahnboat_lab_explainer` omborini yonma-yon papkaga qo'yib, `sh tools/build.sh` ni ishga tushiring.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Почему онтология сейчас — лабораторный обзор (тренды)

Обзор о том, почему онтология — концепция старше 30 лет — снова привлекает внимание по мере роста числа ИИ-агентов, по анонсам, стандартам и цифрам. **Дата отсчёта 13 ноября 2026 г.** Мнения и прогнозы автора не включены.

Сайт: https://adminmrobo.github.io/ontology_trend_report/index.ru.html

## Язык

Этот цикл доступен в оригинале на корейском и в шести зарубежных версиях.

- Выбор: в верхнем меню выберите язык в поле 🌐 или используйте баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Глава | Содержание |
|---|---|
| 1 Обзор в одном взгляде | что произошло · когда · кто · что меняется |
| 2 Введение | Приветствие Доктора и три вопроса, на которые отвечает обзор |
| 3 Что произошло | Хронология публикаций 2025-09 ~ 2026-11: 12 записей |
| 4 Предыстория | Определение онтологии, вехи и объяснение «почему сейчас» |
| 5 Цифры | Прогноз Gartner на 2027 г., квартальная выручка Palantir (рис. 5-1), масштаб графа знаний Google |
| 6 Реакции и спорные вопросы | Позиция A (сначала построить основу) · позиция B (начать с узкой задачи) |
| 7 Что пока неизвестно | Что не подтверждено и какие сроки ждать дальше |
| 8~10 | Заключение (что ждать дальше), пояснение терминов, 28 источников (дата обращения 2026-11-13) |
| Заметка доктора | По одной врезке в каждой главе (8 шт.). Только термины, частые путаницы и связь с предыдущим; без мнений |
| Указатель знаний · пакет | `#kg`, `#export` — узлов 79 · связей 129 · документов 28 |

## Файлы

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, внешний запрос — один шрифт) |
| `src/index.src.html` | Исходный текст (до вставки указателя знаний) |
| `tools/build_kg.py` | Создаются `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Исходник → вставка рисунков → сборка указателя → проверка |
| `kg/check_report.md` | Результат проверки (ошибок 0) |
| `kg/registry_additions.json` | 56 новых ID, которые нужно добавить в `KG_00_registry.json` |
| `docs/image_spec.md` | Размещение иллюстраций Доктора и промпты для будущих рисунков (сцена обложки, серьёзное выражение) |

Пересборка: положите репозиторий `ahnboat_lab_explainer` рядом в ту же папку и выполните `sh tools/build.sh`.

Автор · Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Vì sao bây giờ là bản thể học — Báo cáo nghiên cứu (xu hướng)

Báo cáo này tổng hợp bằng công bố, tiêu chuẩn và số liệu về hiện tượng khái niệm bản thể học hơn 30 năm tuổi được chú ý trở lại cùng với sự gia tăng của tác tử AI. **Mốc thời điểm 13 tháng 11 năm 2026.** Không đưa ý kiến hay dự đoán của tác giả.

Trang: https://adminmrobo.github.io/ontology_trend_report/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| chương | Nội dung |
|---|---|
| 1 Tổng quan trong một trang | Chuyện gì xảy ra · khi nào · ai · điều gì thay đổi |
| 2 Mở đầu | Lời chào của Tiến sĩ và ba câu hỏi mà báo cáo trả lời |
| 3 Đã xảy ra chuyện gì | Dòng thời gian 12 công bố từ 2025-09 đến 2026-11 |
| 4 Bối cảnh | Định nghĩa bản thể học, các cột mốc và giải thích "vì sao bây giờ" |
| 5 Nhìn bằng số liệu | Dự báo Gartner 2027, doanh thu quý của Palantir (hình 5-1), quy mô đồ thị tri thức của Google |
| 6 Phản ứng và tranh luận | Lập trường A (chuẩn bị trước) · lập trường B (bắt đầu hẹp) |
| 7 Điều chưa biết | Điều chưa xác nhận và lịch trình cần theo dõi tiếp |
| 8~10 | Lời kết (lịch trình tiếp theo), chú giải thuật ngữ, 28 nguồn (truy cập 2026-11-13) |
| Ghi chú của Tiến sĩ | Mỗi chương một khung (8 khung). Chỉ có thuật ngữ, điểm dễ nhầm và liên hệ với mạch trước, không có ý kiến |
| Chỉ mục tri thức · gói | `#kg`, `#export` — 79 nút · 129 quan hệ · 28 tài liệu |

## Tệp

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `src/index.src.html` | Bản nội dung gốc (trước khi gắn chỉ mục tri thức) |
| `tools/build_kg.py` | Tạo `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Bản gốc → chèn hình → lắp chỉ mục tri thức → kiểm tra |
| `kg/check_report.md` | Kết quả kiểm tra (0 lỗi) |
| `kg/registry_additions.json` | 56 ID mới cần thêm vào `KG_00_registry.json` |
| `docs/image_spec.md` | Chỉ dẫn tạo bố cục hình minh họa của Tiến sĩ và hình cần có (cảnh bìa, vẻ mặt nghiêm túc) |

Dựng lại: đặt kho `ahnboat_lab_explainer` cạnh thư mục này rồi chạy `sh tools/build.sh`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Vì sao bây giờ là bản thể học — Báo cáo nghiên cứu (xu hướng)

Báo cáo này tổng hợp bằng công bố, tiêu chuẩn và số liệu về hiện tượng khái niệm bản thể học hơn 30 năm tuổi được chú ý trở lại cùng với sự gia tăng của tác tử AI. **Mốc thời điểm 13 tháng 11 năm 2026.** Không đưa ý kiến hay dự đoán của tác giả.

Trang: https://adminmrobo.github.io/ontology_trend_report/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| chương | Nội dung |
|---|---|
| 1 Tổng quan trong một trang | Chuyện gì xảy ra · khi nào · ai · điều gì thay đổi |
| 2 Mở đầu | Lời chào của Tiến sĩ và ba câu hỏi mà báo cáo trả lời |
| 3 Đã xảy ra chuyện gì | Dòng thời gian 12 công bố từ 2025-09 đến 2026-11 |
| 4 Bối cảnh | Định nghĩa bản thể học, các cột mốc và giải thích "vì sao bây giờ" |
| 5 Nhìn bằng số liệu | Dự báo Gartner 2027, doanh thu quý của Palantir (hình 5-1), quy mô đồ thị tri thức của Google |
| 6 Phản ứng và tranh luận | Lập trường A (chuẩn bị trước) · lập trường B (bắt đầu hẹp) |
| 7 Điều chưa biết | Điều chưa xác nhận và lịch trình cần theo dõi tiếp |
| 8~10 | Lời kết (lịch trình tiếp theo), chú giải thuật ngữ, 28 nguồn (truy cập 2026-11-13) |
| Ghi chú của Tiến sĩ | Mỗi chương một khung (8 khung). Chỉ có thuật ngữ, điểm dễ nhầm và liên hệ với mạch trước, không có ý kiến |
| Chỉ mục tri thức · gói | `#kg`, `#export` — 79 nút · 129 quan hệ · 28 tài liệu |

## Tệp

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `src/index.src.html` | Bản nội dung gốc (trước khi gắn chỉ mục tri thức) |
| `tools/build_kg.py` | Tạo `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Bản gốc → chèn hình → lắp chỉ mục tri thức → kiểm tra |
| `kg/check_report.md` | Kết quả kiểm tra (0 lỗi) |
| `kg/registry_additions.json` | 56 ID mới cần thêm vào `KG_00_registry.json` |
| `docs/image_spec.md` | Chỉ dẫn tạo bố cục hình minh họa của Tiến sĩ và hình cần có (cảnh bìa, vẻ mặt nghiêm túc) |

Dựng lại: đặt kho `ahnboat_lab_explainer` cạnh thư mục này rồi chạy `sh tools/build.sh`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)

---

<a id="en"></a>

# Why ontology now — lab report (trends)

A report summarizing, through announcements, standards, and figures, why ontology, a concept more than 30 years old, is drawing renewed attention as AI agents spread. **Reference date: November 13, 2026.** It contains no author opinions or forecasts.

Site: https://adminmrobo.github.io/ontology_trend_report/index.en.html

## Language

This series is available in the original Korean and six translated editions.

- To choose: pick from the 🌐 language selector at the top of the menu, or from the 🌐 banner at the bottom right. Your choice is remembered in the browser.
- Auto-switch: on your first visit to the Korean page, if your browser language is supported, you are moved to that language edition. If you open a translated address, it opens as is.
- Append `?lang=en` to the address to open directly in that language.
- Language edition files follow the pattern `name.langcode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Contents

| Chapter | Content |
|---|---|
| 1 At a glance | What happened · when · who · what changes |
| 2 Introduction | The Doctor's greeting and three questions this report answers |
| 3 What happened | Announcement timeline of 12 events, 2025-09 to 2026-11 |
| 4 Background | What ontology means, milestones, and an explanation of "why now" |
| 5 Looking at the numbers | Gartner's 2027 forecast, Palantir quarterly revenue (Figure 5-1), Google knowledge graph scale |
| 6 Reactions and debates | Position A (build the foundation first) · Position B (start narrow) |
| 7 What we don't know yet | Unconfirmed points and the next schedule to watch |
| 8~10 | Closing note (next schedule), glossary, 28 sources (accessed 2026-11-13) |
| The Doctor's note | One box per chapter (8 total). Terms, easy-to-confuse points, and links to earlier threads only; no opinions. |
| Knowledge index · package | `#kg`, `#export` — 79 nodes · 129 relations · 28 documents |

## Files

| Path | Content |
|---|---|
| `index.html` | Finished page (single file; one external request for a font) |
| `src/index.src.html` | Body source (before the knowledge index is attached) |
| `tools/build_kg.py` | Generates `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Source → insert figures → assemble knowledge index → check |
| `kg/check_report.md` | Check result (0 errors) |
| `kg/registry_additions.json` | 56 new IDs to add to `KG_00_registry.json` |
| `docs/image_spec.md` | Figure placement for the Doctor and generation instructions for the needed figures (cover scene, serious expression) |

To rebuild: place the `ahnboat_lab_explainer` repository in the same folder next to this one, then run `sh tools/build.sh`.

Written by Ahn Sangsun (CEO, M-Robo Inc.)

---

<a id="zh"></a>

# 为什么是现在谈本体——实验室报告（动向）

随着 AI 智能体增多，一个有 30 多年历史的概念——本体——重新受到关注，本报告以发布资料、标准和数字进行梳理。**基准时点 2026 年 11 月 13 日。** 不包含作者的意见或预测。

网站：https://adminmrobo.github.io/ontology_trend_report/index.zh.html

## 语言

本系列有韩语原版和 6 个外语版本可供阅读。

- 选择方法：在页面顶部菜单的 🌐 语言选择框，或右下角 🌐 横幅中选择。所选语言会记录在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言为受支持语言，则会切换到该语言版本。通过译文地址进入时则直接打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名的格式为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 结构

| 章 | 内容 |
|---|---|
| 1 概览 | 发生了什么 · 何时 · 谁 · 有何变化 |
| 2 引言 | 博士的问候以及本报告要回答的三个问题 |
| 3 发生了什么 | 2025-09 ~ 2026-11 发布时间线 12 项 |
| 4 背景 | 本体的含义、里程碑，以及“为什么是现在”的说明 |
| 5 数字看趋势 | Gartner 2027 年预测、Palantir 季度收入（图 5-1）、Google 知识图谱规模 |
| 6 反应与争论 | 立场 A（先行建设）· 立场 B（从小处着手） |
| 7 尚不清楚的内容 | 尚未确认的事项以及接下来需要关注的日程 |
| 8~10 | 结语（后续日程）、术语解释、28 项出处（访问日期 2026-11-13） |
| 博士的备注 | 每章一个提示框（共 8 个）。仅提供术语、易混淆之处以及与前文的联系，不含意见 |
| 知识索引 · 文献包 | `#kg`、`#export` — 节点 79 · 关系 129 · 文献 28 |

## 文件

| 路径 | 内容 |
|---|---|
| `index.html` | 完成版页面（单一文件，外部请求仅一个字体） |
| `src/index.src.html` | 正文原稿（嵌入知识索引之前） |
| `tools/build_kg.py` | 生成 `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | 原稿 → 插入图示 → 组装知识索引 → 检查 |
| `kg/check_report.md` | 检查结果（错误 0） |
| `kg/registry_additions.json` | 需要添加到 `KG_00_registry.json` 的新 ID 共 56 个 |
| `docs/image_spec.md` | 博士的图示位置及待制作图片（封面场景、认真表情）的生成指令 |

重新生成：将 `ahnboat_lab_explainer` 仓库放在同一目录下，执行 `sh tools/build.sh`。

撰文 · 安相善（M-Robo 公司 CEO）

---

<a id="ja"></a>

# なぜ今オントロジーなのか — 研究室レポート（動向）

AIエージェントが増える中で、30年以上前の概念であるオントロジーが再び注目されている現象を、発表・標準・数字で整理したレポートです。**基準時点 2026年11月13日。** 著者の意見や見通しは含みません。

サイト：https://adminmrobo.github.io/ontology_trend_report/index.ja.html

## 言語

このシリーズは、韓国語の原本と外国語版6つで読めます。

- 選び方：画面最上部のメニューの 🌐 言語選択ボックス、または右下の 🌐 バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え：韓国語のページに初めて入ったとき、ブラウザの言語が対応言語なら、その言語版に移ります。翻訳版のアドレスで入ればそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版のファイル名は `名前.言語コード.html` の形です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | すぐ見る |
|---|---|---|
| 한국어 | `index.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [すぐ見る](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## 構成

| 章 | 内容 |
|---|---|
| 1 ひと目で見る | 何が・いつ・誰が・何が変わるか |
| 2 はじめに | 博士の挨拶と、このレポートが答える3つの問い |
| 3 何が起きたか | 2025-09〜2026-11 の発表タイムライン12件 |
| 4 背景 | オントロジーの意味、マイルストーン、「なぜ今」の説明 |
| 5 数字で見る | Gartnerの2027年予測、Palantirの四半期売上（図5-1）、Google知識グラフの規模 |
| 6 反応と論点 | 立場A（先に整える）・立場B（小さく始める） |
| 7 まだわかっていないこと | 未確認のことと、次に見るべき日程 |
| 8~10 | むすび（次に見る日程）、用語解説、出典28件（アクセス日 2026-11-13） |
| 博士のメモ | 章ごとに一つの箱（8つ）。用語・紛らわしい点・前の流れとのつながりだけで、意見は含みません |
| 知識索引 · パッケージ | `#kg`、`#export` — ノード 79 · 関係 129 · 文献 28 |

## ファイル

| 経路 | 内容 |
|---|---|
| `index.html` | 完成ページ（一つのファイル、外部リクエストはフォント一つ） |
| `src/index.src.html` | 本文の原本（知識索引を付ける前） |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` を生成 |
| `tools/build.sh` | 原本 → 図の差し込み → 知識索引の組み立て → 点検 |
| `kg/check_report.md` | 点検結果（エラー 0） |
| `kg/registry_additions.json` | `KG_00_registry.json` に追加する新しいID 56件 |
| `docs/image_spec.md` | 博士の図の配置と、受け取る図（表紙の場面、真剣な表情）の生成指示文 |

作り直し：`ahnboat_lab_explainer` リポジトリを同じフォルダの隣に置いて `sh tools/build.sh`。

執筆 · 安商善（株式会社M-Robo 代表）

---

<a id="uz"></a>

# Nega endi ontologiya — tadqiqot hisoboti (trend)

AI agentlar koʻpaygani sari 30 yildan ortiq yoshdagi ontologiya tushunchasi yana diqqat markaziga chiqmoqda. Bu hisobot e’lonlar, standartlar va raqamlar asosida tuzilgan. **Holat sanasi: 2026-yil 13-noyabr.** Muallifning fikri yoki bashorati kiritilmagan.

Sayt: https://adminmrobo.github.io/ontology_trend_report/index.uz.html

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda ko'rish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlash ro'yxatidan yoki pastki o'ng burchakdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik o'tish: koreys sahifasiga birinchi kirganingizda, brauzer tili qo'llab-quvvatlanadigan bo'lsa, o'sha tildagi nashrga o'tiladi. Tarjima manzili bilan kirsangiz, shu holatda ochiladi.
- Manzil oxiriga `?lang=en` kabi qo'shsangiz, o'sha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` ko'rinishida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ko'rish |
|---|---|---|
| 한국어 | `index.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ko'rish](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Tuzilma

| bob | Mazmun |
|---|---|
| 1 Bir qarashda | nima bo'ldi · qachon · kim · nima o'zgardi |
| 2 Kirish | Doktorning salomi va hisobot javob beradigan uchta savol |
| 3 Nima bo'ldi | 2025-09 ~ 2026-11 e'lonlari vaqt jadvali, 12 ta |
| 4 Fon | Ontologiyaning ta'rifi, bosqichlar va "nega endi" haqida |
| 5 Raqamlarda | Gartnerning 2027 yil prognozi, Palantirning choraklik daromadi (rasm 5-1), Google bilim grafigi hajmi |
| 6 Munosabat va bahs | A pozitsiya (avval tayyorlanadi) · B pozitsiya (tordan boshlanadi) |
| 7 Hali noma'lum | Tasdiqlanmagan masalalar va keyingi kuzatiladigan muddatlar |
| 8~10 | Xulosa (keyingi kuzatuv muddatlari), atamalar izohi, 28 ta manba (kirish sanasi 2026-11-13) |
| Doktorning eslatmasi | Har bob uchun bitta quti (8 ta). Atamalar, chalkashtiradigan joylar va oldingi oqim bilan bog'liqlik, fikr yo'q |
| Bilimlar indeksi · to'plam | `#kg`, `#export` — tugun 79 · munosabat 129 · manba 28 |

## Fayllar

| Yo'l | Mazmun |
|---|---|
| `index.html` | Tayyor sahifa (bitta fayl, tashqi so'rov faqat shrift uchun) |
| `src/index.src.html` | Asl matn (bilimlar indeksi qo'shilishidan oldin) |
| `tools/build_kg.py` | `kg/kg.json` · `refs.json` · `meta.json` yaratildi |
| `tools/build.sh` | Asl matn → rasm joylash → bilimlar indeksini yig'ish → tekshiruv |
| `kg/check_report.md` | Tekshiruv natijasi (xatolar 0) |
| `kg/registry_additions.json` | `KG_00_registry.json` ga qo'shiladigan 56 ta yangi ID |
| `docs/image_spec.md` | Doktor rasmlarini joylash va olinadigan rasmlar (muqova sahnasi, jiddiy ifoda) uchun yaratish ko'rsatmasi |

Qayta yaratish: `ahnboat_lab_explainer` omborini yonma-yon papkaga qo'yib, `sh tools/build.sh` ni ishga tushiring.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari)

---

<a id="ru"></a>

# Почему онтология сейчас — лабораторный обзор (тренды)

Обзор о том, почему онтология — концепция старше 30 лет — снова привлекает внимание по мере роста числа ИИ-агентов, по анонсам, стандартам и цифрам. **Дата отсчёта 13 ноября 2026 г.** Мнения и прогнозы автора не включены.

Сайт: https://adminmrobo.github.io/ontology_trend_report/index.ru.html

## Язык

Этот цикл доступен в оригинале на корейском и в шести зарубежных версиях.

- Выбор: в верхнем меню выберите язык в поле 🌐 или используйте баннер 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, откроется версия на этом языке. Если вы пришли по адресу перевода, страница откроется как есть.
- Чтобы сразу открыть нужный язык, добавьте к адресу, например, `?lang=en`.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Состав

| Глава | Содержание |
|---|---|
| 1 Обзор в одном взгляде | что произошло · когда · кто · что меняется |
| 2 Введение | Приветствие Доктора и три вопроса, на которые отвечает обзор |
| 3 Что произошло | Хронология публикаций 2025-09 ~ 2026-11: 12 записей |
| 4 Предыстория | Определение онтологии, вехи и объяснение «почему сейчас» |
| 5 Цифры | Прогноз Gartner на 2027 г., квартальная выручка Palantir (рис. 5-1), масштаб графа знаний Google |
| 6 Реакции и спорные вопросы | Позиция A (сначала построить основу) · позиция B (начать с узкой задачи) |
| 7 Что пока неизвестно | Что не подтверждено и какие сроки ждать дальше |
| 8~10 | Заключение (что ждать дальше), пояснение терминов, 28 источников (дата обращения 2026-11-13) |
| Заметка доктора | По одной врезке в каждой главе (8 шт.). Только термины, частые путаницы и связь с предыдущим; без мнений |
| Указатель знаний · пакет | `#kg`, `#export` — узлов 79 · связей 129 · документов 28 |

## Файлы

| Путь | Содержание |
|---|---|
| `index.html` | Готовая страница (один файл, внешний запрос — один шрифт) |
| `src/index.src.html` | Исходный текст (до вставки указателя знаний) |
| `tools/build_kg.py` | Создаются `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Исходник → вставка рисунков → сборка указателя → проверка |
| `kg/check_report.md` | Результат проверки (ошибок 0) |
| `kg/registry_additions.json` | 56 новых ID, которые нужно добавить в `KG_00_registry.json` |
| `docs/image_spec.md` | Размещение иллюстраций Доктора и промпты для будущих рисунков (сцена обложки, серьёзное выражение) |

Пересборка: положите репозиторий `ahnboat_lab_explainer` рядом в ту же папку и выполните `sh tools/build.sh`.

Автор · Ahn Sangsun (генеральный директор M-Robo)

---

<a id="vi"></a>

# Vì sao bây giờ là bản thể học — Báo cáo nghiên cứu (xu hướng)

Báo cáo này tổng hợp bằng công bố, tiêu chuẩn và số liệu về hiện tượng khái niệm bản thể học hơn 30 năm tuổi được chú ý trở lại cùng với sự gia tăng của tác tử AI. **Mốc thời điểm 13 tháng 11 năm 2026.** Không đưa ý kiến hay dự đoán của tác giả.

Trang: https://adminmrobo.github.io/ontology_trend_report/index.vi.html

## Ngôn ngữ

Loạt bài này có bản gốc tiếng Hàn và 6 bản ngoại ngữ.

- Cách chọn: chọn trong hộp 🌐 Ngôn ngữ ở menu đầu trang, hoặc biểu ngữ 🌐 ở góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự chuyển: lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là một ngôn ngữ được hỗ trợ thì sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/ontology_trend_report/index.vi.html) |
<!-- /i18n:langtable -->

## Cấu trúc

| chương | Nội dung |
|---|---|
| 1 Tổng quan trong một trang | Chuyện gì xảy ra · khi nào · ai · điều gì thay đổi |
| 2 Mở đầu | Lời chào của Tiến sĩ và ba câu hỏi mà báo cáo trả lời |
| 3 Đã xảy ra chuyện gì | Dòng thời gian 12 công bố từ 2025-09 đến 2026-11 |
| 4 Bối cảnh | Định nghĩa bản thể học, các cột mốc và giải thích "vì sao bây giờ" |
| 5 Nhìn bằng số liệu | Dự báo Gartner 2027, doanh thu quý của Palantir (hình 5-1), quy mô đồ thị tri thức của Google |
| 6 Phản ứng và tranh luận | Lập trường A (chuẩn bị trước) · lập trường B (bắt đầu hẹp) |
| 7 Điều chưa biết | Điều chưa xác nhận và lịch trình cần theo dõi tiếp |
| 8~10 | Lời kết (lịch trình tiếp theo), chú giải thuật ngữ, 28 nguồn (truy cập 2026-11-13) |
| Ghi chú của Tiến sĩ | Mỗi chương một khung (8 khung). Chỉ có thuật ngữ, điểm dễ nhầm và liên hệ với mạch trước, không có ý kiến |
| Chỉ mục tri thức · gói | `#kg`, `#export` — 79 nút · 129 quan hệ · 28 tài liệu |

## Tệp

| Đường dẫn | Nội dung |
|---|---|
| `index.html` | Trang hoàn chỉnh (một tệp, chỉ một yêu cầu bên ngoài là phông chữ) |
| `src/index.src.html` | Bản nội dung gốc (trước khi gắn chỉ mục tri thức) |
| `tools/build_kg.py` | Tạo `kg/kg.json` · `refs.json` · `meta.json` |
| `tools/build.sh` | Bản gốc → chèn hình → lắp chỉ mục tri thức → kiểm tra |
| `kg/check_report.md` | Kết quả kiểm tra (0 lỗi) |
| `kg/registry_additions.json` | 56 ID mới cần thêm vào `KG_00_registry.json` |
| `docs/image_spec.md` | Chỉ dẫn tạo bố cục hình minh họa của Tiến sĩ và hình cần có (cảnh bìa, vẻ mặt nghiêm túc) |

Dựng lại: đặt kho `ahnboat_lab_explainer` cạnh thư mục này rồi chạy `sh tools/build.sh`.

Viết bởi Ahn Sangsun (Giám đốc điều hành M-Robo)
