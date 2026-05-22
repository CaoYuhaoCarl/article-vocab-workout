---
name: group_format_template
description: Must strictly follow the following example markdown format below and ensure all fields are correctly populated when being triggered.
---

在套用下面模板时，优先给“词族明显、迁移价值高、课堂上容易连带讲解”的词补一行简洁的 `派生词:`。
控制在 1–3 个高价值 family members；不是每个词都要有，但这类词不要长期漏掉。

```
## **Group x**
共20词 (简单:X, 中等:X, 难:X, 超难:X)

**word1** /word1_phonetic/ [word_frequncy(COCA rank)]

n.装置；设备；方法；策略；手段
例句: I can't believe I have to wear this device on my arm for the next month.

──────────────────────────────

**word2** /word1_phonetic/ [word_frequncy(COCA rank)]

n.装置；设备；方法；策略；手段
例句: I can't believe I have to wear this device on my arm for the next month.
派生词: word2ed v. (过去式/过去分词); word2ing adj. 示例派生; word2er n. 示例派生

──────────────────────────────

...

**word20** /word1_phonetic/ [word_frequncy(COCA rank)]

n.装置；设备；方法；策略；手段
例句: I can't believe I have to wear this device on my arm for the next month.

──────────────────────────────
```

> **派生词: 示例说明**（实际输出时删除此注释块）
> 下面是一个包含所有字段的完整真实条目范例，供格式参考：
>
> ```
> **survive** /səˈvaɪv/ [2800]
>
> v. 在……中活下来；幸存；继续存在
> 例句: Very few businesses survived the economic crisis.
> 派生词: survived v. (过去式/过去分词); survival n. 幸存; survivor n. 幸存者
>
> ──────────────────────────────
> ```
>
> `派生词:` 规则：
> - 仅对词族明显、迁移价值高的词添加，不强制每条都有
> - 控制在 1–3 个高价值 family members
> - 文中使用的屈折/派生形式优先列入(放在 `派生词:` 第一位)，帮助学生建立 headword 与原文的联系
> - **不再使用 `[ARTICLE_FORM]` 之类的 sentinel 标记**。文中形式按其语法身份直接写出"形式 + 词性 + 含义/形态注释"，与其他派生词同结构。分两类处理：
>
>   **类型 1 — 屈折派生**（-ed / -ing / 复数 / 比较级最高级）：含义≈headword，省略中文释义，只标语法形态。
>   ```
>   派生词: survived v. (过去式/过去分词); survival n. 幸存; survivor n. 幸存者
>   派生词: vibrations n. (复数); vibrate v. 振动
>   派生词: faster adv. (比较级 ← fast); fastest adv. 最快地
>   ```
>
>   **类型 2 — 真派生 / 词义偏移**（形容词化、名词化、词义转化）：补完整中文释义，必要时加搭配/语境注释。
>   ```
>   派生词: exposed adj. 暴露在……下的(过去分词作形容词); exposure n. 接触
>   派生词: triggered v. 触发了(过去式;常与 by 搭配); trigger n. 诱因
>   派生词: sensing v.-ing 在感知;n. 感测能力; sensor n. 传感器
>   ```
>
> - 判断属于哪一类：先看这个屈折形式在文中是不是承担了与 headword 不同的语法/语义功能（如过去分词作形容词、动名词作主语、复数变可数等）。是 → 类型 2；只是单纯的时态/单复数变化 → 类型 1。

> **更多条目示例**（不同形态覆盖：含派生词 / 不含派生词 / 搭配为主）
>
> ```
> **scarce** /skers/ [4500]
>
> adj. 稀缺的；不足的
> 例句: Clean water is becoming increasingly scarce in many regions.
> 搭配: scarce resources / scarce supply
>
> ──────────────────────────────
> ```
>
> ```
> **launch** /lɔːntʃ/ [1200]
>
> v. 发起；推出；发射
> 例句: The government launched a new campaign to reduce plastic waste.
> 搭配: launch a campaign / launch a product / launch an investigation
> 派生词: launched v. (过去式/过去分词); launcher n. 发射器
>
> ──────────────────────────────
> ```
