---
# You can also start simply with 'default'
theme: default
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Як перетворити LLM на агента?
info: |
  ## Як перетворити LLM на агента?

# apply unocss classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable MDC Syntax: https://sli.dev/features/mdc
mdc: true
# take snapshot for each slide in the overview
overviewSnapshots: true
---

# Як перетворити LLM на агента?

В'ячеслав Колдовський, SoftServe

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    <carbon:arrow-right class="inline"/>
  </span>
</div>

<!-- <div class="m-6 flex gap-2 fixed bottom-0 left-0">
  <a href="https://www.youtube.com/c/programmingmentorua">
    <div class="h-8 w-8">
      <img src="/pm-logo.jpg" class="h-full w-full rounded-full"/>
    </div>
  </a>
</div> -->

<style>
  a {
    text-decoration: none;
    border: 2.4px solid transparent;
  }
  a:hover {
    border-color: var(--slidev-theme-primary);
  }
</style>

<!--
The last comment block of each slide will be treated as slide notes. It will be visible and editable in Presenter Mode along with the slide. [Read more in the docs](https://sli.dev/guide/syntax.html#notes)
-->

---
layout: image-left
image: /vyacheslav-koldovskyy.png
---

# В'ячеслав Колдовський

- Ph.D, доцент
- 20+ років в IT
- SoftServe Academy Competence Manager
- Certified Google Cloud Professional Architect, nVidia Generative AI LLMs Associate
- Ентузіаст Практичного AI, керівник центру GenAI в IT STEP University
- Ютубер: [youtube.com/@programmingmentorua](https://www.youtube.com/@programmingmentorua)
- Блогер: [t.me/programmingmentor](https://t.me/programmingmentor)
- Лінкедін: [koldovsky](https://www.linkedin.com/in/koldovsky/)

---
layout: center
---

# Чому ми говоримо про агентів?

---

# Найпростіше використання LLM

<div class="w-full flex justify-center mt-20">
  <img src="/how-works-prompt-llm-result.png" class="w-4/5"/>
</div>

---

# Промт - це значно більше, ніж просто команда для LLM

<div class="w-full flex justify-center mt-20">
  <img src="/how-works-prompt-expanded.png" class="w-4/5"/>
</div>

---

# Найпростіший агент

<div class="w-full flex justify-center mt-20">
  <img src="/how-works-agent-simple.png" class="w-4/5"/>
</div>

---

# Агент з інструментами та пам'яттю

<div class="w-full flex justify-center mt-20">
  <img src="/how-works-agent-memory-tools.png" class="w-4/5"/>
</div>

---

# Анімація роботи агента

<div class="w-full flex justify-center mt-20">
  <img src="/agent-loop-animation.gif" class="w-4/5"/>
</div>

---

# Ключові особливості агентів

- Агент має ціль, яку він прагне досягти.
- Агент отримує контекст для виконання задач.
- Агент має пам'ять для збереження стану між кроками.
- Агент має інструменти для виконання задач.
- Агент може планувати послідовність дій.
- Агент здатний до саморефлексії та корекції помилок.

---

# Які бувають агенти для розробки?

- **Повністю автономні**: Cognition **Devin**, SWE-agent (SWE-bench), OpenDevin, AutoGPT (Dev/Code агенти)

- **Агенти в IDE (Human in the loop)**: GitHub Copilot Chat, Cursor IDE, Codeium Chat, JetBrains AI Assistant / Junie, Sourcegraph Cody, AWS Q Developer, Roo Code / Cline, Kiro

- **Гібридні**: GitHub Copilot Workspace, Copilot Autofix, Replit Agents, OpenDevin, SWE-agent

- **CLI агенти (Terminal)**: Claude Code, Codex CLI, GitHub Copilot in the CLI, Cursor CLI, Aider, Gemini CLI

- **Хмарні агенти**: Vercel V0, Replit Agent, bolt.new

---
layout: center
---

# Context Engineering - ключова навичка для розробки агентів

---

# Що таке Context Engineering?

<div class="mt-20"></div>

> Context engineering is building dynamic systems to provide the right information and tools in the right format such that the LLM can plausibly accomplish the task.
>
> Інженерія контексту — це побудова динамічних систем, які надають потрібну інформацію та інструменти у правильному форматі, щоб LLM могла правдоподібно виконати завдання.
>
> — Harrison Chase, Co-Founder and CEO at LangChain

---

# Як Context Engineering співвідноситься з іншими навичками?

<div class="w-full flex justify-center mt-20">
  <img src="/context-engineering.png" class="w-4/5"/>
</div>

---

# Чому Context Engineering важливий для розробки агентів?

- Незважаючи на те, що моделі підтримують все більше контексту, це не означає, що вони можуть використовувати його ефективно.
- Найкращі результати отримуються коли в контексті є виключно релевантна інформація і водночас немає нічого зайвого.

---
layout: center
---

## Наскільки дорого може коштувати користуватися агентами?

<div class="flex justify-center mt-5">
  <Tweet class="w-1/2" id="1964819755644412087" />
</div>

---
layout: center
---

# Фреймворки для розробки агентів

---

# Популярні фреймворки/платформи/SDK

- LangChain
- LangGraph
- LlamaIndex
- SmolAgents
- OpenAI Agents SDK
- OpenAI Swarm
- CrewAI
- AutoGen
- n8n
- ...
- розробка без фреймворків

---

# LangChain

- Фреймворк для LLM-додатків з великою екосистемою інтеграцій.
- Фокус на лінійних flows.
- Для агентів часто використовується з LangGraph.
- Підходить для простих чат-ботів, RAG.

---

# LangGraph

- Оркестрація стано-залежних агентів із підтримкою циклів та багатокрокових планів.
- Контроль стану, чекпойнтинг, можливість людських втручань.
- Supervisor для ієрархічних multi-agent систем.
- Працює автономно або разом з LangChain.
- Підходить для Agentic RAG.

---

# LlamaIndex

- Фреймворк для RAG/агентів з модулями пам’яті та стану.
- Workflows – контрольовані багатокрокові процеси.
- Інструменти для складних документів (парсинг, екстракція).
- Підходить для knowledge-heavy сценаріїв.

---

# SmolAgents (Hugging Face)

- Мінімалістична бібліотека «агенти, що думають кодом».
- Пишуть код, виконують, надають відповідь.
- Простий API, невелика кодова база – швидкий старт.
- Підтримка «computer use» через керування браузером.
- Добре для експериментів і локальних моделей.

---

# OpenAI Swarm

- Навчальний/експериментальний фреймворк для координації кількох агентів.
- Прості примітиви Agent та «handoff».
- Зручно для прототипів і розуміння патернів координації.

---

# OpenAI Agents SDK

- SDK з мінімальними примітивами; еволюція ідей зі Swarm.
- Інтеграція з Responses API: web-search, document-search, computer use.
- Фокус на продакшн-готових інтеграціях у стек OpenAI.

---

# CrewAI

- Python-фреймворк для multi-agent автоматизації без залежності від LangChain.
- Концепції: Crews, Flows, guardrails, memory, інструменти.
- Інтеграції, visibility, HITL.

---

# AutoGen

- Відкритий фреймворк для побудови multi-agent застосунків (LLM-to-LLM + human-in-the-loop).
- Модель роботи – «автоматизований чат» між агентами з підтримкою інструментів і виконання коду.
- Підтримує автономне виконання та втручання людини під час діалогу.
- AutoGen Studio – low-code інтерфейс для швидкого прототипування, налагодження та оцінювання агентів.
- Екосистема розширень; кросмовна підтримка Python і .NET.

---

# n8n

- No-code/low-code оркестрація з вузлом AI Agent.
- Агент викликає інструменти та інші агенти як «tools».
- Підтримка пам’яті, контексту, популярних LLM-провайдерів.
- Добре для швидких інтеграцій у бізнес-процеси.

---

# Розробка без фреймворків

- Дуже корисно щоб повчитися
- Максимальна гнучкість і контроль над кодом
- Можна використовувати будь-які мови програмування, платформи і т.д.
- Без зайвих залежностей (немає проблем з ліцензіями, версіями, оновленнями, вразливостями бібліотек і т.д.)
- Код гарно генерується за допомогою AI :)
- Більше підходить для простих завдань

---
layout: center
---

# 12-Factor Agents - Principles for building reliable LLM applications

<div class="w-full flex justify-center mt-5">
  <img src="/12fa.png" class="w-1/2"/>
</div>

<div class="w-full flex justify-center mt-4">
  <a href="https://hlyr.dev/12fa" target="_blank">https://hlyr.dev/12fa</a>
</div>

---

# Agentic RAG

---

# Що таке RAG і навіщо він потрібен?

Коли ми задаємо питання LLM-моделі, вона використовує лише свої власні general knowledge.

General knowledge - це все, що знає LLM-модель про світ, але є кілька ключових недоліків:

1. Модель не знає про свіжі дані після cutoff date.
2. General knowledge розподілені нерівномірно і деяку інформацію вона знає добре, а деяку погано і галюцинує.
3. Не знає про специфічні дані конкретної компанії, проєкту і т.д.

RAG - один зі способів вирішення цих проблем.

---

# Яка основна проблема у RAG?

Якщо ми не знайдемо коректний і релевантний контекст, то модель дасть некоректну відповідь, може прогалюцинувати і користувач не завжди про це здогадається.

---

# Як це вирішує Agentic RAG?

- Агент підключається на етапі індексації
- Пошук релевантного контексту може бути багатокроковим
- Агент приймає рішення чи достатньо йому контексту
- Може використовувати інші інструменти для отримання більш релевантного контексту
- Процес адаптивний

---

<div class="w-full flex justify-center">
  <img src="/n8n-agentic-rag.png" class="w-4/5"/>
</div>

<div class="w-full flex justify-center mt-4">
  <a href="https://blog.n8n.io/agentic-rag/" target="_blank">https://blog.n8n.io/agentic-rag/</a>
</div>

---

<div class="w-full flex justify-center">
  <img src="/n8n-agentic-rag-sample.png" class="w-4/5"/>
</div>

---

# CAG - альтернатива RAG

- CAG - Cache Augmented Generation
- Дозволяє завантажити і закешувати контекст
- Підходить для статичних даних, які поміщаються в контекстне вікно моделі
- Може не заміняти RAG, а використовуватися разом з ним

---

# Fine-tuning LLM як альтернатива RAG

- Підходить для даних, що рідко змінюються
- Може бути складно в реалізації і підтримці

---
layout: end
---

# Дякую за увагу!

<div class="flex justify-center w-full h-30 items-center">
  <img src="/slides-qr.png" class="w-25 h-25"/>
</div>

<div class="w-full flex justify-center">
  <a href="https://programmingmentor.github.io/2025-neoversity-agents/">https://programmingmentor.github.io/2025-neoversity-agents/</a>
</div>
