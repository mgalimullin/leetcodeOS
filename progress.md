# Leetcode Progress Tracker

**Goal:** 3 problems per week. Build confidence across all core patterns.
**Started:** 2026-12-10

---

## Weekly Progress
*(Mon–Sun weeks. Target: 3/week)*

| Week | Completed | Target | Status |
|------|-----------|--------|--------|
| 2026-12-07 – 2026-12-13 | 1 | 3 | on track |
| 2026-12-14 – 2026-12-20 | 3 | 3 | on track |
| 2026-12-21 – 2026-12-27 | 1 | 3 | on track |

---

## Stats
- Total solved: 5
- Easy: 4 | Medium: 1 | Hard: 0
- Tracker active since: 2026-12-10

---

## Problem Log
*(sorted most recent first | Attempts = number of submissions before accepted)*

| Date | # | Title | Difficulty | Category | Attempts | Notes |
|------|---|-------|------------|----------|----------|-------|
| 2026-12-23 | 3 | Longest Substring Without Repeating Characters | Medium | Sliding Window | 1 | Solved (conf 3, borderline pass). Struggled with index/left-boundary handling. Approach: hash set of current-window chars; on duplicate, walk left pointer removing chars until duplicate gone (O(n) amortized, correct). Missed the cleaner canonical: fixed array of last-occurrence indices → jump left directly to `last[s[right]]+1`, no while-loop. 3rd time defaulting to hash instead of array (see #242, #1). First Medium, first Sliding Window. |
| 2026-12-17 | 1 | Two Sum | Easy | Arrays & Hashing | 1 | Solved w/ LeetCode hint (conf 3). 2-pass: map value→list of indices + second pass + `i != idx`. Missed the canonical one-pass solution: store value→single index, "check complement before inserting" so same element never pairs with itself. Same question-membership as #217. |
| 2026-12-17 | 125 | Valid Palindrome | Easy | Two Pointers | 1 | Solved but NOT independently (conf 2) — struggled long, fixed 2 bugs after hints. Missed: (1) case-insensitivity (`tolower`), (2) alphanumeric incl. digits (`isalnum`, not just letters). Passed all edge cases locally (incl "0P"→false, "aA"→true). Re-review scheduled (fail → Reps reset, EF↓). |
| 2026-12-17 | 242 | Valid Anagram | Easy | Arrays & Hashing | 1 | Solved via sort (O(n log n)); accepted (conf 4). Missed the array-of-frequencies solution (O(n)/O(1) space) — the actual teaching point. Lesson: "is anagram" = equal char frequencies; small known range (26 letters) → count-array, not hash. |
| 2026-12-10 | 217 | Contains Duplicate | Easy | Arrays & Hashing | 1 | Accepted first submit (conf 4). Aha: "seen before?" → O(1) lookup. Didn't think of sorting alternative — lesson: transform-the-data move. Syntax: missing #include <vector> (LeetCode compiles, standalone doesn't). |

---

## Spaced Repetition Queue
*(SM-2 algorithm — see CLAUDE.md. Sort: ascending Next Review.)*

| # | Title | Last Review | Reps | EF | Interval (d) | Next Review | Fails | Skips |
|---|-------|-------------|------|------|--------------|-------------|-------|-------|
| 125 | Valid Palindrome | 2026-12-22 | 0 | 1.86 | 1 | 2026-12-26 | 2 | 1 |
| 3 | Longest Substring Without Repeating | 2026-12-23 | 1 | 2.36 | 3 | 2026-12-26 | 0 | 0 |
| 242 | Valid Anagram | 2026-12-22 | 2 | 2.5 | 7 | 2026-12-29 | 0 | 0 |
| 1 | Two Sum | 2026-12-22 | 2 | 2.6 | 7 | 2026-12-29 | 0 | 0 |

---

## Parked Problems
*(Pulled from SR rotation after 3 consecutive fails or manually. Retry after completing bridge problems.)*

| # | Title | Pattern | Parked On | Reason | Bridge Problems |
|---|-------|---------|-----------|--------|-----------------|

*(none currently)*

---

## Retired Problems
*(Removed from active rotation by user choice — outgrown, duplicate, or personally disliked. Problem Log entries remain as history. No further reviews scheduled.)*

| # | Title | Pattern | Retired On | Reason |
|---|-------|---------|------------|--------|
| 217 | Contains Duplicate | Arrays & Hashing | 2026-12-17 | Решена с 1-й попытки (conf 4); пользователь не видит ценности в повторении — outgrown |

---

## Pattern Targets
*(Target counts loosely aligned with NeetCode 150. Gap = Target − Solved. Prioritize patterns with high Gap and stale Last New.)*

| Pattern | Target | Solved | Gap | Last New | Days Stale | Priority |
|---------|--------|--------|-----|----------|------------|----------|
| Arrays & Hashing | 10 | 3 | **7** | 2026-12-17 | 0 | 🟢 on track |
| Two Pointers | 5 | 1 | **4** | 2026-12-17 | 0 | 🔥 urgent |
| Sliding Window | 6 | 1 | **5** | 2026-12-23 | 0 | 🔥 urgent |
| Stack | 7 | 0 | **7** | never | — | 🔥 urgent |
| Binary Search | 7 | 0 | **7** | never | — | 🔥 urgent |
| Linked List | 10 | 0 | **10** | never | — | 🔥 urgent |
| Trees | 12 | 0 | **12** | never | — | 🔥 urgent |
| Tries | 3 | 0 | **3** | never | — | 🔥 urgent |
| Heap / Priority Queue | 7 | 0 | **7** | never | — | 🔥 urgent |
| Backtracking | 8 | 0 | **8** | never | — | 🔥 urgent |
| Graphs | 10 | 0 | **10** | never | — | 🔥 urgent |
| Dynamic Programming | 12 | 0 | **12** | never | — | 🔥 urgent |
| Greedy | 8 | 0 | **8** | never | — | 🔥 urgent |
| Intervals | 5 | 0 | **5** | never | — | 🔥 urgent |
| Bit Manipulation | 5 | 0 | **5** | never | — | 🔥 urgent |
| Math | 3 | 0 | **3** | never | — | 🔥 urgent |

---

## Category Coverage

| Category | Problems Solved | Coverage Notes |
|----------|----------------|----------------|
| Arrays & Hashing | 3 | #217 Contains Duplicate, #242 Valid Anagram, #1 Two Sum. Lesson to carry: small known range → count-array; else hash. One-pass "check complement before insert" is the canonical #1 pattern. |
| Two Pointers | 1 | #125 Valid Palindrome (conf 2 — solved w/ help). Two-pointer idiom: move both ends inward, skip non-alnum, compare case-insensitively. Re-review 12-18. |
| Sliding Window | 1 | #3 Longest Substring Without Repeating Characters (Medium, conf 3). Lesson: fixed array of last-occurrence index beats hash-set + while-loop shrink. Store position, not presence. |
| Stack | 0 | Not started |
| Binary Search | 0 | Not started |
| Linked List | 0 | Not started |
| Trees | 0 | Not started |
| Tries | 0 | Not started |
| Heap / Priority Queue | 0 | Not started |
| Backtracking | 0 | Not started |
| Graphs | 0 | Not started |
| Dynamic Programming | 0 | Not started |
| Greedy | 0 | Not started |
| Intervals | 0 | Not started |
| Bit Manipulation | 0 | Not started |
| Math | 0 | Not started |

---

## Weak Spots Summary
*(use this to prioritize new problems — fills in as you go)*

_(none yet — start solving and patterns with high Gap will surface here)_

---

## Requested Problems
*(Problems from interviews or specific areas to practice — prioritize these in upcoming sessions)*

| # | Title | Source | Date Added | Status |
|---|-------|--------|------------|--------|

---

## Session Notes
<!-- Add notes from each session here -->

### 2026-12-10 — Session 1
- Solved **#217 Contains Duplicate** (Easy, Arrays & Hashing) — accepted first submit, confidence 4.
- **Aha:** "have I seen this value before?" → structure with O(1) lookup (hash set). Recurring trick — will show up in #1 Two Sum, #128 Longest Consecutive Sequence.
- **Lesson:** didn't consider the sorting alternative (O(n log n) / O(1) space — duplicates become adjacent after sort). Habit to build: after an O(n) solution, ask "what if I sort / count / transform the data — does it get simpler?" Trade-offs: hash set wins on speed, sort wins on memory.
- **Syntax lesson:** solution compiled on LeetCode but was missing `#include <vector>` — LeetCode's harness hides missing includes. Standalone compile catches it.

### 2026-12-17 — Session 2
- **Retired #217 Contains Duplicate** — решена с 1-й попытки (conf 4), пользователь не хочет повторять. Паттерн засчитан; задача убрана из SM-2-очереди, осталась в Problem Log как история.
- **Solved #242 Valid Anagram** (Easy, Arrays & Hashing) — via `std::sort` (O(n log n)), accepted, confidence 4.
- **Lesson (aha missed):** решил через сортировку, но не рассмотрел массив-счётчик частот. Ключевой инсайт #242: «быть анаграммой» ≡ «частоты символов равны»; диапазон известный и малый (26 латинских букв) → массив `int[26]` (O(n) время, O(1) память), не хэш-таблица. Связь с #217: там диапазон `-10^9..10^9` → нужен hash; здесь 26 букв → массив. Выбор структуры = диапазон значений.
- **Solved #1 Two Sum** (Easy, Arrays & Hashing) — через hash-map, conf 3, решено с подсказкой из LeetCode. Решение было 2-проходное (map value→список индексов + `i != idx`). **Aha:** каноническое решение — однопроходное, «проверяем дополнение до вставки», один индекс на значение; самоспаривание исключено автоматически, не нужно ни списков, ни проверки `i != idx`. Вопрос-членство — прямое продолжение #217.
- **Мини-повтор #1 (тот же день):** воспроизвёл однопроходный hash **самостоятельно, без подглядывания** — инсайт «проверь дополнение до вставки» зафиксирован. Рассмотрел также сортировку+два указателя (O(n log n)): понял, что она медленнее асимптотически, но на маленьких входах LeetCode реально быстрее из-за констант (hash-оверхед против кэш-дружелюбного `std::sort`). Усвоил: Big-O vs измеренный wall-clock — разные критерии.
- **Solved #125 Valid Palindrome** (Easy, Two Pointers) — **conf 2, НЕ самостоятельно**: долго упирался, два бага по подсказке. Баги: (1) не игнорировал регистр (`tolower`), (2) фильтровал только буквы, а надо `isalnum` (буквы+цифры) — из-за этого `"0P"`→true вместо false. После фикса все 11 краевых случаев прошли локально. **SM-2 = fail:** Reps→0, EF 2.5→2.18, Interval 1 день, Next Review 2026-12-18. Первая задача в Two Pointers; неделя закрыта 3/3. Push в GitHub теперь работает.

### 2026-12-22 — Session 3
- **Ревизия #125 Valid Palindrome — снова fail (conf 2).** Не решил самостоятельно: пришёл с решением, в котором был **UB из-за порядка операндов в `&&`** — `s[begin]` индексировался ДО проверки `begin < s.size()`. Когда указатель выходит за границу (строка из одних знаков пунктуации), это чтение за пределы памяти (UB), «работает» только из-за нуль-терминатора `std::string`. Фикс: границу проверять ПЕРВОЙ (`while(begin < s.size() && !isalnum(s[begin]))`). После исправления код корректен, все краевые случаи (`""`, `"aA"`, `"0P"`, `"..."`, `".,a,."`) проходят.
- **Урок (паттерн, C++-специфика):** порядок операндов в `&&` важен — всё, что слева, вычисляется первым. При доступе к массиву/строке по индексу граница должна стоять в условии ПЕРЕД индексированием.
- **Урок (алгоритм):** граница внутреннего `while` определяет, нужен ли `break` на пересечение. Вариант с границей `l < r` — указатели встречаются, но не обгоняют → `break` не нужен (канон для #125). Вариант с границей `begin < s.size()` / `end >= 0` — указатели могут разойтись → нужен явный `if (!(begin < end)) break;`. Оба корректны, канон короче.
- **SM-2 #125 = fail №2:** Reps→0, EF 2.18→1.86, Interval 1, Next Review 2026-12-23, Fails→2. Ещё один fail (Fails=3) → авто-парк. Two Pointers остаётся 🔥 слабым.
- Мелочь на заметку: `isalnum`/`tolower` принимают `int` (unsigned char) — для signed `char` формально UB; `static_cast<unsigned char>` чище.
- **Ревизия #242 Valid Anagram — pass (conf 4).** Решил через `unordered_map<char,int>` (инкремент на `s`, декремент на `t`, проверка всех нулей) — корректно, O(n)/O(1). **Но снова НЕ дошёл до массива `int[26]`** — тот же пропущенный в первый раз инсайт. Закреплено правило: малый известный диапазон (26 букв) → массив-счётчик; велик/неизвестен (как `-10^9..10^9` в #217) → hash. Канон: `cnt[c-'a']`. SM-2 pass: Reps 1→2, EF 2.5 (стабилен), Interval 3→7, Next 2026-12-29.
- **Follow-up #242 (Unicode):** разобрали, что такое кодовая точка (числовой id символа, до ~1.1M). `int[26]` ломается на Unicode (диапазон огромен, `c-'a'` бессмыслен). Адаптация: `unordered_map<char32_t,int>` по кодовым точкам. Твоё исходное map-решение уже Unicode-устойчиво. Нюанс: в UTF-8 символ = несколько байтов, итерировать надо по кодовым точкам, а не по `char`. Sort-решение устойчиво к Unicode на уровне байтов.
- **Ревизия #1 Two Sum — pass (conf 5, идеально).** Воспроизвёл каноническое **однопроходное** решение «проверь дополнение до вставки» самостоятельно, без подсказок — инсайт, пропущенный 12-17, теперь полностью закреплён. `map.find(target-nums[i])` → return, затем `map[nums[i]]=i`. Самоспаривание (`[3,3]`, target 6) исключено автоматически, т.к. проверка идёт ДО вставки. SM-2 pass: Reps 1→2, EF 2.5→2.6, Interval 3→7, Next 2026-12-29.

### 2026-12-23 — Session 4
- **Solved #3 Longest Substring Without Repeating Characters** (Medium, Sliding Window) — **conf 3** (pass), первая задача в Sliding Window и первый Medium. Решение: hash-set символов текущего окна; при повторе — идти слева, удаляя символы до дубликата. Корректно, O(n) амортизированно (каждый символ вставляется/удаляется 1 раз).
- **Урок (повтор, 3-й раз):** снова по умолчанию пошёл в hash вместо массива (#242, #1, #3). Алфавит ASCII → `int[128]`.
- **Урок (инсайт):** «проблемы с индексами» — не случайность, а следствие выбора структуры. Hash-set хранит *факт присутствия*, но не *позицию* → чтобы сдвинуть окно, приходится удалять по одной (возня с границами). Канон: хранить **индекс последнего вхождения** в массиве (`int last[128]`), тогда левая граница **перепрыгивается** `left = max(left, last[s[right]]+1)` без while-цикла. Связь с #1: храним позицию, а не факт. Если бы Unicode → `unordered_map` (правило диапазона из #242).
- **SM-2 #3 (новое, conf 3 pass):** Reps=1, EF 2.5→2.36, Interval 3, Next 2026-12-26.
- **#125 Valid Palindrome — skip (не в настроении ревизию сейчас).** Next Review 2026-12-23→2026-12-26, Skips 1. Fails остаётся 2 (авто-парк при 3). Не давать новую Two Pointers, пока #125 не закрыта.
