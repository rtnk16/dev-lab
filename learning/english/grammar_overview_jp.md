# 英語の文法の全体像

[English](grammar_overview.md) · [リポジトリ](../../README_jp.md)

英語の文型と文法を1ページで見渡すための地図です。学校で英語を学んだ日本語話者を主な読者としています。まず文の組み立てを説明し、次に5文型、動詞の仕組み（時制・相・助動詞・態・法）、準動詞、節、名詞句、修飾語、特殊な構文の順に扱います。各項目には短い例文を付けています。完全な文法書ではなく参照用の地図なので、詳しくは参考資料を参照してください。

この先で使う用語：

- **品詞：** 名詞・動詞・形容詞など、語の種類。
- **句：** 1つの中心語（主要部）を核にした語のまとまり。例：*the old house*（名詞句、主要部は*house*）。
- **節：** 独自の主語と動詞を持つまとまり。*She left*は節で、*after she left*も*after*で始まる節です。
- **文：** 単独で成り立つ1つ以上の節。
- **定形動詞：** 時制を表し、主語と一致する動詞（*she **works***）。**非定形**（*to work*、*working*、*worked*）はそれ自体では時制を表しません。
- **S / V / O / C / M：** 主語、動詞、目的語、補語、修飾語（副詞的要素）。日本の学校文法で文型を表すのに使う記号です。

## 全体像

```mermaid
flowchart TB
    SENT["文"] --> CL["節<br/>（主語＋定形動詞）"]
    CL --> ROLES["節の要素<br/>S / V / O / C / M"]
    ROLES --> PAT["5文型<br/>SV, SVC, SVO, SVOO, SVOC"]
    ROLES --> PHR["各要素を句が埋める"]
    PHR --> NP["名詞句<br/>冠詞・名詞・代名詞"]
    PHR --> VP["動詞句<br/>時制・相・助動詞・態・法"]
    PHR --> AP["形容詞句／副詞句"]
    PHR --> PP["前置詞句"]
    PHR --> NF["準動詞句<br/>to不定詞・-ing形・過去分詞"]
    CL --> SUB["従属節<br/>名詞節・関係詞節・副詞節"]
    SUB -.->|"節が要素になれる"| ROLES
    VP --> WORD["語と語形"]
    NP --> WORD
```

図の読み方：

- 上から下へ読みます。**文**は**節**からなり、各節は**要素**（S、V、O、C、M）を持ち、各要素は**句**が埋め、句は**語**でできています。
- 5文型は、節がどの要素を必要とするかを表し、主に動詞によって決まります。
- 点線の矢印は入れ子を表します。節全体が、より大きな節の主語・目的語・修飾語になれます（*I know **that she left***）。長い文はこうして組み立てられます。
- 文法の大部分は動詞句が担います。時制、相、法性、態、法はすべて動詞句に表れます。

## 基本の部品

### 品詞

| 品詞 | 働き | 例 |
| --- | --- | --- |
| 名詞 | 物・人・考えを表す | *book, water, Tokyo, idea* |
| 代名詞 | 名詞句の代わりをする | *I, me, mine, myself, this, who* |
| 動詞 | 動作や状態。節の中心 | *run, be, have, seem* |
| 形容詞 | 名詞を説明する | *big, happy, interesting* |
| 副詞 | 動詞・形容詞・副詞・節を修飾する | *quickly, very, often, however* |
| 限定詞 | 名詞を特定する | *a, the, this, my, some, every* |
| 前置詞 | 名詞句をほかの部分とつなぐ | *in, on, at, of, with, despite* |
| 接続詞 | 語や節をつなぐ | *and, but, or* / *because, if, although* |
| 間投詞 | 単独で感情を表す | *oh, wow, ouch* |

- 1つの語が複数の品詞に属することがあります。*I **light** a candle*（動詞）、*the **light***（名詞）、*a **light** bag*（形容詞）。

### 文の種類

| 種類 | 働き | 例 |
| --- | --- | --- |
| 平叙文 | 述べる | *She lives in Osaka.* |
| 疑問文 | 尋ねる | *Does she live in Osaka?* |
| 命令文 | 命令・依頼 | *Open the window.* / *Don't be late.* / *Let's go.* |
| 感嘆文 | 感嘆 | ***What** a nice day!* / ***How** fast he runs!* |

節の数による分類：

- **単文：** 節が1つ。*I stayed home.*
- **重文：** *and, but, or, so*で節を並べる。*It rained, **so** I stayed home.*
- **複文：** 主節＋従属節。*I stayed home **because it rained**.*

## 5文型

5文型は、Onions（1904）に由来し日本で広く使われている教育用のモデルです。要点は**動詞が、節に必要なほかの要素を決める**ことです。*yesterday*や*in the park*などの修飾語（M）はどの文型にも付け加えられ、文型を変えません。

```mermaid
flowchart LR
    V["動詞"] --> Q1{"目的語が必要？"}
    Q1 -->|"いいえ"| Q2{"Sを説明する<br/>補語が必要？"}
    Q2 -->|"いいえ"| P1["SV"]
    Q2 -->|"はい"| P2["SVC<br/>S = C"]
    Q1 -->|"はい"| Q3{"いくつ・どんな種類？"}
    Q3 -->|"目的語1つ"| P3["SVO<br/>S ≠ O"]
    Q3 -->|"目的語2つ"| P4["SVOO<br/>give O1 O2"]
    Q3 -->|"目的語＋補語"| P5["SVOC<br/>O = C"]
```

動詞から読み始め、目的語を取るか、ほかに何が必要かを順に判断します。

| 文型 | 見分け方 | 例 | 代表的な動詞 |
| --- | --- | --- | --- |
| 第1文型（SV） | ほかに必要な要素がない | *Birds **fly**.* / *He **lives** in Kobe.* | *go, come, arrive, happen, live*（＋場所） |
| 第2文型（SVC） | S = C | *She **is** a nurse.* / *He **looks** tired.* | *be, become, seem, look, get, turn, remain, sound* |
| 第3文型（SVO） | S ≠ O | *I **read** the book.* | 大部分の動詞：*have, like, make, see, discuss* |
| 第4文型（SVOO） | O1（人）がO2（物）を受け取る | *She **gave** me a pen.* | *give, send, show, teach, buy, make, ask* |
| 第5文型（SVOC） | O = C（OがCの状態） | *They **named** the dog Pochi.* / *The news **made** me happy.* | *make, keep, leave, find, call, name, think* |

混同しやすい点：

- *He lives **in Kobe***はSVです。場所の句は意味上必要ですが、5文型では副詞的要素（M）として扱います。Quirkら（1985）はこれを別の型**SVA**とし、さらに**SVOA**（*Put the book **on the shelf***）を加えて7文型としています。
- SVOOはふつうSVO＋前置詞に書き換えられます。*She gave a pen **to** me*（*give, send, show, teach*）／ *He bought a pen **for** me*（*buy, make, cook, find*）。
- SVOとSVOCの違い：*I found **the book easy**.*（その本が易しいと分かった。O = CなのでSVOC）と*I found **the book easily**.*（その本を簡単に見つけた。SVO＋M）。
- 第5文型のCには名詞・形容詞のほか準動詞も入ります。*I saw him **cross** the road.* / *I heard my name **called**.* / *I want you **to come**.*
- *There is / are*の文は、ふつう本当の主語が動詞の後ろに来るSVとして扱います。*There **is** a cat on the roof.*

## 動詞の仕組み

```mermaid
flowchart LR
    MOD["助動詞<br/>（任意）<br/>will, can, must"] --> PERF["完了<br/>（任意）<br/>have + -ed"]
    PERF --> PROG["進行<br/>（任意）<br/>be + -ing"]
    PROG --> PASS["受動<br/>（任意）<br/>be + -ed"]
    PASS --> MAIN["本動詞"]
```

図は動詞句の中の助動詞の決まった順序を表します。任意の各部分が、次の語の形を決めます。法助動詞の後は原形、*have*の後は過去分詞、進行の*be*の後は*-ing*形、受動の*be*の後は過去分詞です。4つすべてを使うと*The house **might have been being painted***になります。時制と主語との一致を表すのは最初の語だけです。

### 動詞の形

| 形 | 規則動詞 | 不規則動詞 | 用途 |
| --- | --- | --- | --- |
| 原形 | *work* | *go* | 助動詞・*to*の後、命令文 |
| 3人称単数現在 | *works* | *goes* | *he/she/it*の現在 |
| 過去形 | *worked* | *went* | 過去時制 |
| 過去分詞 | *worked* | *gone* | 完了、受動 |
| 現在分詞／動名詞 | *working* | *going* | 進行形、-ing形 |

### 時制と相

英語で動詞の形として表れる時制は2つ（現在・過去）です。未来の意味は*will*や*be going to*などで表します。これに2つの相（完了・進行）を組み合わせると、よく教わる12の形になります。

| | 単純 | 進行 | 完了 | 完了進行 |
| --- | --- | --- | --- | --- |
| 現在 | *I work* | *I am working* | *I have worked* | *I have been working* |
| 過去 | *I worked* | *I was working* | *I had worked* | *I had been working* |
| 未来（*will*） | *I will work* | *I will be working* | *I will have worked* | *I will have been working* |

- **現在形：** 習慣、事実、予定表。*Water **boils** at 100 °C.* / *The train **leaves** at 9.*
- **現在進行形：** 今まさに進行中、一時的なこと、確定した近い予定。*I**'m reading**.* / *I**'m meeting** him tomorrow.*
- **現在完了：** 今につながる過去の出来事。結果、経験、継続、完了。*I **have lost** my key*（まだ見つかっていない）。***Have** you ever **been** to Kyoto?* *I **have lived** here for ten years.* 終わった過去の時点とは使いません。~~*I have seen him yesterday*~~ → *I **saw** him yesterday*。
- **過去完了：** 過去のある時点よりさらに前。*When I arrived, the train **had left**.*
- **完了進行形：** ある時点まで続いている動作。*I**'ve been waiting** for an hour.*
- **状態動詞**（*know, like, belong, own*）はふつう進行形にしません。~~*I am knowing*~~。
- **未来の表し方：** *will*（予測、その場の決定）、*be going to*（予定、根拠のある予測）、現在進行形（手配済みの予定）、現在形（時刻表）。
- **時や条件を表す節**では、未来のことも現在形で表します。*Call me when you **arrive***（~~*will arrive*~~ではない）。

### 助動詞

法助動詞は後ろに原形を取り、*-s*が付かず、疑問文・否定文で*do*を使いません。

| 助動詞 | 主な意味 | 例 |
| --- | --- | --- |
| *can / could* | 能力、許可、可能性 | *She **can** swim.* / ***Could** you help me?* |
| *may / might* | 許可、可能性 | *It **might** rain.* |
| *must* | 義務（話し手の判断）、強い確信 | *You **must** stop.* / *He **must** be tired.* |
| *have to* | 義務（外部の事情） | *I **have to** work on Sunday.* |
| *should / ought to* | 助言、当然 | *You **should** rest.* |
| *will / would* | 未来、意志、習慣、丁寧な依頼 | ***Would** you like tea?* |
| *shall* | 申し出、提案（主にイギリス英語） | ***Shall** we go?* |
| *need, dare, had better, used to* | 準助動詞 | *You **had better** leave.* / *I **used to** smoke.* |

- **否定の意味が異なる：** *must not*は「禁止」、*don't have to*は「必要がない」。
- **助動詞＋完了形**は過去について述べます。*He **must have forgotten***（忘れたに違いない）、*You **should have told** me*（言ってくれればよかったのに）、*She **can't have seen** it*（見たはずがない）。

### 態（能動態と受動態）

- 受動態は*be*＋過去分詞で、能動態の目的語が主語になります。*The cat ate the fish.* → *The fish **was eaten** (by the cat).*
- 行為者が不明・重要でない・明らかなとき、または話題を先に置きたいときに使います。
- すべての時制で使えます。*is being built*、*has been built*、*will be built*、*must be built*。
- SVOOからは2通りの受動態ができます。*I **was given** a pen.* / *A pen **was given** to me.*
- SVOC → *The dog **was named** Pochi.*
- 知覚動詞と*make*は受動態で*to*が必要です。*They made him wait.* → *He **was made to wait**.*
- *get*を使う受動態（くだけた言い方、変化を表すことが多い）：*He **got fired**.*
- 句動詞は不変化詞を残します。*The meeting **was put off**.*

### 法：仮定法と条件文

学習文法の「仮定法」は、事実でない状況を表すために**時制を1つ過去にずらした形**を使うことです。現在の非現実には過去形、過去の非現実には過去完了を使います。

| 種類 | if節 | 主節 | 意味 | 例 |
| --- | --- | --- | --- | --- |
| ゼロ条件 | 現在形 | 現在形 | 一般的な真理 | *If you heat ice, it **melts**.* |
| 第1条件（直説法） | 現在形 | *will*＋原形 | 現実にありうる未来 | *If it **rains**, I**'ll stay** home.* |
| 第2条件（仮定法過去） | 過去形（*were*） | *would/could/might*＋原形 | 現在の非現実、起こりにくい未来 | *If I **were** rich, I **would** travel.* |
| 第3条件（仮定法過去完了） | 過去完了 | *would have*＋過去分詞 | 過去の非現実 | *If I **had studied**, I **would have passed**.* |
| 混合 | 過去完了 | *would*＋原形 | 過去の原因、現在の結果 | *If I **had taken** the job, I **would be** in Tokyo now.* |

- 改まった言い方では人称にかかわらず*were*を使います。*If I **were** you*。
- **ifを使わない倒置**（改まった言い方）：***Had I known**, I would have come.* / ***Were it** not for water, …* / ***Should you** need help, call me.*
- **wish / if only / as if / It's time：** *I wish I **were** taller.* / *I wish I **had gone**.* / *He talks **as if** he **knew** everything.* / *It's time we **left**.*
- **Without：** *Without* / *But for* your help, I **would have failed**.
- **仮定法現在**（要求などの語の後で原形）：*I suggest that he **be** present.* / *It is essential that she **attend**.* イギリス英語では*should attend*もよく使います。

## 準動詞

```mermaid
flowchart LR
    NF["準動詞"] --> INF["to不定詞<br/>to do"]
    NF --> BARE["原形不定詞<br/>do"]
    NF --> ING["-ing形<br/>doing"]
    NF --> PP["過去分詞<br/>done"]
    INF --> F1["名詞・形容詞・副詞的用法"]
    ING --> F2["動名詞（名詞の働き）<br/>または分詞（形容詞・副詞の働き）"]
    PP --> F3["形容詞・副詞の働き<br/>受動・完了の意味"]
```

準動詞を使うと、動詞は自分の目的語や修飾語を保ったまま、大きな節の中で名詞・形容詞・副詞として働けます。

### to不定詞

- **名詞的用法：** ***To learn** languages is fun.* → ふつうは***It** is fun **to learn** languages.* / *I want **to go**.*
- **形容詞的用法**（名詞の後ろ）：*I have nothing **to do**.* / *a house **to live in***。
- **副詞的用法：** 目的*I came **to see** you*、感情の原因*I'm glad **to meet** you*、結果*He grew up **to be** a doctor*、判断の根拠*He must be rich **to buy** that*。
- **意味上の主語：** *It is easy **for me** to swim.* / *It is kind **of you** to help*（人の性質を表す形容詞のとき）。
- **疑問詞＋to：** *I don't know **what to say** / **how to swim***。
- **too / enough：** *too tired **to walk*** / *old enough **to drive***。
- **完了形・受動態：** *He seems **to have been** ill.* / *I want **to be invited***。

### 原形不定詞

- 助動詞と*do*の後：*I **can swim***。
- 使役動詞の後：*make / let / have*＋O＋原形。*She **made** me **cry**.* / ***Let** me **know**.*
- 知覚動詞の後：*see / hear / feel / watch*＋O＋原形（動作の全体）または*-ing*（進行中）。*I saw him **cross** / **crossing** the road.*
- *help*＋（to）原形、*had better*・*would rather*＋原形。

### 動名詞（名詞として働く-ing形）

- 主語、目的語、補語、前置詞の目的語になります。***Swimming** is fun.* / *I enjoy **reading**.* / *Thank you for **coming**.*
- 動名詞の意味上の主語：*I don't mind **his / him** smoking.*
- よく使う決まった表現：*be used to **-ing***、*look forward to **-ing***、*It's no use **-ing***、*There's no **-ing***、*feel like **-ing***、*cannot help **-ing***。

### 動詞の後にto不定詞か動名詞か

| 型 | 動詞 |
| --- | --- |
| to不定詞だけ | *want, hope, decide, plan, promise, refuse, expect, manage, afford* |
| 動名詞だけ | *enjoy, finish, mind, avoid, give up, practice, suggest, consider, deny, miss, admit* |
| 両方、意味は同じ | *begin, start, like, love, hate, continue* |
| 両方、意味が違う | *remember / forget*（to＝これからすること、-ing＝過去の記憶）、*stop*（*stop to smoke*＝タバコを吸うために立ち止まる、*stop smoking*＝禁煙する）、*try*（to＝しようと努める、-ing＝試しにやってみる）、*regret* |

- 目安：to不定詞は先のこと（まだしていないこと）、動名詞は実際のことや進行中のことを指すことが多いです。

### 分詞

- **形容詞として：** *-ing*形は能動・「させる」側、過去分詞は受動・「される」側。*a **boring** film* / *a **bored** student*、*a **broken** window*、*the man **standing** there*、*a car **made** in Japan*。
- **SVC / SVOC：** *He sat **reading**.* / *I kept you **waiting**.* / *I had my hair **cut**.*
- **分詞構文**（副詞の働き。改まった書き言葉）：
  - ***Walking** along the street, I met Tom.*（= When I was walking …）
  - ***Written** in easy English, the book is popular.*（受動）
  - ***Having finished** my work, I went home.*（主節より前の動作）
  - ***Not knowing** what to do, she cried.*（否定）
  - **独立分詞構文：** ***The weather being** fine, we went out.*（独自の主語を持つ）
  - **付帯状況のwith：** *He listened **with his eyes closed**.*
  - 慣用表現：*Generally speaking*、*Judging from*、*Considering*。
- **懸垂分詞**（誤り）：~~*Walking along the street, a dog barked at me.*~~ 分詞の意味上の主語は主節の主語と一致させます。

### 使役動詞

| 動詞 | 型 | 意味 |
| --- | --- | --- |
| *make* | O＋原形 | 強制的にさせる |
| *let* | O＋原形 | 許してさせる |
| *have* | O＋原形／O＋過去分詞 | してもらう、～される |
| *get* | O＋to不定詞／O＋過去分詞 | 説得してさせる、～してもらう |

*I **had** my car **repaired**.* / *I **got** him **to help** me.* / *She **had** her bag **stolen***（被害の経験）。

## 節と接続詞

### 等位接続詞

- *and, but, or, so, for, nor, yet*は対等な要素をつなぎます。相関的な組み合わせ：*both A and B*、*either A or B*、*neither A nor B*、*not A but B*、*not only A but (also) B*、*B as well as A*。
- 命令文＋*and / or*：*Hurry up, **and** you'll catch the bus. / **or** you'll miss it.*

### 名詞節

S、O、Cになります。

- ***that*：** *I think (**that**) he is right.* / ***It** is true **that** she left.* / *The fact **that** …*（同格）。
- ***whether / if*：** *I don't know **whether / if** he will come.*（*if*は主語や前置詞の後には使わない）
- **間接疑問**（平叙文の語順）：*Do you know **where she lives**?*（~~*where does she live*~~ではない）
- ***what*と*-ever*：** ***What** he said is true.* / *Take **whatever** you like.*

### 関係詞節

名詞（**先行詞**）を修飾します。

| 先行詞 | 主格 | 目的格 | 所有格 |
| --- | --- | --- | --- |
| 人 | *who / that* | *who(m) / that /（省略）* | *whose* |
| 物 | *which / that* | *which / that /（省略）* | *whose / of which* |

- *The man **who called** you is my uncle.* / *The book (**that**) I bought is good.* / *a girl **whose** father is a pilot*。
- 目的格の関係代名詞は省略できますが、主格は省略できません（話し言葉の*there is*の後を除く）。
- **thatが好まれる場合：** 最上級、*all, the only, the first*、*something*などの後。*the best film **that** I've seen*。
- **前置詞＋関係代名詞：** *the house **in which** I live* = *the house (**which**) I live **in***。~~*in that*~~は不可。
- **関係副詞：** *where*（場所）、*when*（時）、*why*（理由）、*how*（方法。*the way*か*how*のどちらか一方だけ）。*the town **where** I was born* / *the day **when** we met*。
- **制限用法と非制限用法：** コンマで区切ると補足情報になり、*that*は使えません。*My brother, **who** lives in Paris, is a chef.*（兄弟は1人だけ）。*which*は前の節全体を指すこともあります。*He passed, **which** surprised us.*
- ***what***は「～するもの・こと」で、先行詞を取りません。*This is **what** I want.*
- **複合関係詞：** *whoever, whatever, whichever*。譲歩も表します。***Whatever** happens, I'll go.*
- **疑似関係代名詞：** *as, than, but*。*such books **as** you need*。

### 副詞節

| 意味 | 接続詞 | 例 |
| --- | --- | --- |
| 時 | *when, while, before, after, until, since, as soon as, once, by the time* | ***As soon as** I got home, it rained.* |
| 理由 | *because, since, as, now that* | ***Since** you're here, let's start.* |
| 条件 | *if, unless, provided (that), as long as, in case* | ***Unless** you hurry, you'll be late.* |
| 譲歩 | *although, though, even if, even though, while, whereas* | ***Although** it was cold, we swam.* |
| 目的 | *so that, in order that, in case, lest* | *Speak up **so that** everyone can hear.* |
| 結果・程度 | *so … that, such … that* | *It was **so** hot **that** I couldn't sleep.* |
| 様態・比較 | *as, as if, as though, like*（くだけた言い方） | *Do **as** I say.* |

- *because*は*why*への答え、*so*は結果を示します。*although*と*but*は一緒に使いません。
- 倒置による譲歩：***Young as** he is, he is wise.*

### 話法（間接話法）

- 伝達動詞が過去形なら、時制を1つ過去にずらします（時制の一致）。*"I am tired."* → *He said (that) he **was** tired.* *am→was, did→had done, will→would, can→could*。
- 代名詞と時・場所の語を変えます。*now→then, today→that day, here→there, tomorrow→the next day, ago→before*。
- 今も真実なら時制をずらさなくてもかまいません。*She said she **likes** sushi.*
- 疑問文 → *asked if / 疑問詞*＋平叙文の語順。*He asked me **where I lived***。
- 命令文 → *told / asked*＋O＋*to*。*She told me **to wait**.*

## 名詞句

### 名詞

- **可算名詞：** *a book, two books*。**不可算名詞：** *water, information, advice, furniture, news, homework*。*a*を付けず複数形にもせず、単位で数えます。*a piece of advice*、*a glass of water*。
- 可算・不可算で意味が変わる名詞：*a paper*（新聞）／*paper*（紙）、*a glass*（コップ）／*glass*（ガラス）、*an experience*（1回の体験）／*experience*（経験）。
- **集合名詞：** *family, team, police*（*police*は常に複数扱い。*family*はイギリス英語では単数・複数どちらの扱いもある）。
- **所有格：** *Tom's bag*、*the girls' room*、*the roof **of** the house*（物はふつう*of*を使う）。
- 不規則な複数形：*children, men, feet, mice, sheep, data*（改まった複数形）。

### 冠詞

```mermaid
flowchart TB
    N["名詞"] --> K{"聞き手はどれのことか<br/>分かるか？"}
    K -->|"はい：既出、唯一、<br/>文脈で特定される"| THE["the"]
    K -->|"いいえ"| C{"可算名詞の単数？"}
    C -->|"はい"| A["a / an"]
    C -->|"いいえ：複数・不可算"| Z["冠詞なし<br/>（またはsome）"]
```

名詞から始め、聞き手がそれを特定できるかを考えます。

- ***a / an***は音で選びます。*an hour*、*a university*。
- ***the***は唯一のものや決まった場合に使います。*the sun*、*the world*、*the piano*（楽器を演奏する）、*the first*、最上級、*the Pacific*、*the United States*、*the rich*（= 金持ちの人々）。
- **無冠詞：** 一般的な複数・不可算（*Dogs are loyal*、*I like music*）、食事、ほとんどの国名・都市名、本来の目的で使う施設。*go to **school** / **bed** / **church***、*by **bus***。
- 総称の単数：***The** tiger is endangered.* / ***A** tiger is a cat.*

### 代名詞

| 主格 | 目的格 | 所有格（限定詞） | 所有代名詞 | 再帰代名詞 |
| --- | --- | --- | --- | --- |
| I | me | my | mine | myself |
| you | you | your | yours | yourself / yourselves |
| he | him | his | his | himself |
| she | her | her | hers | herself |
| it | it | its | — | itself |
| we | us | our | ours | ourselves |
| they | them | their | theirs | themselves |

- **単数の*they*：** 性別が不明または示されていない1人を指します。*Someone left **their** umbrella.*
- ***it*の用法：** 天候・時間・距離（*It's raining*）、後ろの節を指す形式主語・形式目的語（*It is hard to say* / *I find **it** hard to say*）、強調構文（後述）。
- ***one***は可算名詞の代わりをします。*I lost my pen, so I bought a new **one***。
- **不定代名詞：** *some/any-, every-, no-*＋*body/one/thing*。*other / another / the other / others / the others*：*One is red, **the other** is blue.*

### 限定詞と数量詞

| 可算名詞と | 不可算名詞と | 両方と |
| --- | --- | --- |
| *many, few, a few, several, each, every, both* | *much, little, a little* | *some, any, no, all, most, a lot of, plenty of, enough* |

- *a few / a little*は「少しある」（肯定的）、*few / little*は「ほとんどない」（否定的）。
- *some*は肯定文や勧誘、*any*は否定文・疑問文、または「どれでも」の意味で使います。
- *each*（個別に）／*every*（全体として）は単数の動詞を取ります。*all / both / either / neither*：*Neither answer **is** correct.*

### 主語と動詞の一致

- 動詞は主語の中心語に一致します。*The box of apples **is** heavy.*
- *A and B*は複数。*either A or B / neither A nor B / not only A but B*はBに一致。*A as well as B*はAに一致。
- *The number of*＋複数名詞は単数扱い、*A number of*は複数扱い。
- *Every / each*＋単数。*one of the*＋複数名詞＋単数の動詞。

## 修飾語

### 形容詞

- **限定用法**（*a **happy** child*）と**叙述用法**（*The child is **happy***）。叙述用法だけのもの：*afraid, alive, asleep, alone*。
- *-thing/-one/-body*の後：*something **cold***。
- **語順：** 評価 → 大きさ → 新旧 → 形 → 色 → 出所 → 材料 → 用途＋名詞。*a **lovely small old round red Italian wooden** dining table*（3つを超えることはまれ）。

### 比較

| 形 | 規則 | 例 |
| --- | --- | --- |
| *-er / -est* | 1音節の語、*-y*で終わる2音節の語の多く | *tall, taller, tallest*、*happy, happier* |
| *more / most* | 長い語、*-ful, -less, -ous, -ing* | *more beautiful, most careful* |
| 不規則 | | *good/well–better–best*、*bad–worse–worst*、*many/much–more–most*、*little–less–least*、*far–farther/further* |

- **同等比較：** *as … as* / *not as (so) … as*、*twice as big as*。
- **比較級：** *taller **than***。比較級の強調は*much / far / even / a lot*。
- **最上級：** *the tallest **in** the class / **of** all*、*one of the best players*。
- **構文：** ***The more**, **the better**.* / *Prices are getting **higher and higher**.* / *No other mountain in Japan is **as high as** Fuji*（最上級の意味）。/ *He is **no more** a fool **than** I am.*
- ラテン語由来の比較は*to*を使います。*superior **to***、*prefer A **to** B*。

### 副詞

- **種類：** 様態（*quickly*）、場所（*here*）、時（*yesterday*）、頻度（*always, usually, often, sometimes, rarely, never*）、程度（*very, quite, too*）、文修飾（*fortunately, however*）。
- **位置：** 頻度の副詞は一般動詞の前、*be*動詞と最初の助動詞の後に置きます。*She **always** walks.* / *She is **always** late.* / *I have **never** seen it.*
- 文末ではふつう様態 → 場所 → 時の順です。*He worked **hard there yesterday***。
- 形が似ていて意味が違う語：*hard*（熱心に）／*hardly*（ほとんど～ない）、*late / lately*、*near / nearly*、*high / highly*。
- ***very***と***much***：*very*は形容詞・副詞に、*much*は比較級や動詞の過去分詞に付けます。*much better*。

### 前置詞

- **時：** *at* 7 o'clock / noon、*on* Monday / May 5、*in* May / 2026 / the morning。*for*（期間の長さ）と*during*（どの期間か）、*by*（期限）と*until*（継続）、*since*（起点）。
- **場所：** *at*（点）、*on*（面に接して）、*in*（範囲・空間の中）。
- **その他：** *by*（行為者、手段）、*with*（道具、同伴）、*of*（所属、部分）、*for*（目的、利益）、*about*、*despite*、*instead of*、*because of*。
- **句動詞**（動詞＋不変化詞）：*give up, look after, put off, turn on*。分離できる句動詞で目的語が代名詞なら、間に置きます。*turn **it** on*（~~*turn on it*~~ではない）。

## 疑問・否定・その他の構文

### 疑問文

- **Yes/No疑問文：** 助動詞を先頭に置き、なければ*do*を使います。***Do** you like it?* / ***Have** you finished?*
- **疑問詞疑問文：** *what, who, which, whose, where, when, why, how*（＋*many/much/long/often*）。主語を尋ねるときは*do*が不要です。***Who** broke it?*と***Who** did you see?*
- **付加疑問：** 肯定・否定を反対にし、助動詞を合わせます。*You're coming, **aren't you**?* / *Let's go, **shall we**?* / *Open it, **will you**?*
- **否定疑問文への答え：** 相手への同意ではなく事実で答えます。*Don't you like it?* — ***No**, I don't.*（「はい、好きではありません」。この日本語の「はい」は英語では*No*になります。）

### 否定

- *not*、*never*、*no*、*none*、*nothing*、*neither*と、準否定語*hardly, scarcely, seldom, rarely, few, little*。
- **部分否定：** *not all / not always / not every / not both*は「すべてが～というわけではない」。*Not all students passed.* **全体否定：** *None of them passed.* / *I don't like **either**.*
- 標準英語では二重否定を使いません。~~*I don't know nothing*~~。
- ***not*を使わない否定表現：** *the last person to lie*、*far from easy*、*anything but easy*、*fail to*。

### 倒置

- 否定・限定の語が文頭に来たとき：***Never have I** seen such a thing.* / ***Not only did he** come, but…* / ***Hardly had I** arrived **when** it started raining.* / ***Only then did I** realize it.*
- *So / Neither*＋助動詞＋主語：*"I'm tired." "**So am I**." / "**Neither do I**."*
- 場所・方向の語が文頭に来たとき（*be*や移動の動詞）：***Here comes** the bus.* / ***On the hill stands** a castle.*
- 仮定法の倒置（「法」の節を参照）。

### 強調と焦点

- **強調構文：** ***It was** Tom **that / who** broke the window.* 1つの要素に焦点を当てます。
- **疑似分裂文：** ***What I need is** a rest.*
- **強調の*do*：** *I **do** like it.* / ***Do** come in.*
- **前置：** ***This book** I really like.*

### 省略と代用

- 繰り返しの語を省きます。*I can swim and (I can) dive.* / *"Are you coming?" "Yes, I **am**."*
- 副詞節で主語が主節と同じで*be*動詞があるとき：*While (I was) **in Paris**, I met her.* / *If (it is) **necessary**, call me.*
- 代用：*I think **so**. / I hope **not**.* / *He runs faster than I **do***。

### 同格と挿入

- *My friend **Ken** lives here.* / *Tokyo, **the capital of Japan**, is huge.*
- 挿入：*He is, **I believe**, honest.*

### 名詞中心の表現（名詞構文・無生物主語）

- 改まった英語では、日本語やくだけた英語なら動詞で言うところを名詞で表すことがよくあります。*His **arrival** surprised us*（= *That he arrived …*）。*A **few minutes' walk** brought us to the park*（無生物主語。「数分歩くと公園に着いた」）。隠れた節として読むと訳しやすくなります。

## 参考資料

いずれも定評のある文法書です。このノートの執筆時にはオンラインで開いて確認していません。内容は、これらで広く教えられている事項に沿っています。

- Randolph Quirk, Sidney Greenbaum, Geoffrey Leech, Jan Svartvik, *A Comprehensive Grammar of the English Language*, Longman, 1985 — 7つの節の型（SV、SVO、SVC、SVA、SVOO、SVOC、SVOA）の出典。
- Rodney Huddleston, Geoffrey K. Pullum, *The Cambridge Grammar of the English Language*, Cambridge University Press, 2002 — 時制・相・法・節の種類についての現代的な分析。
- Michael Swan, *Practical English Usage*, 4th edition, Oxford University Press, 2016 — 学習者向けの語法参考書。
- C. T. Onions, *An Advanced English Syntax*, 1904 — 日本の学校文法で使われる5文型モデルの起源。
- Cambridge Dictionary「English Grammar Today」：<https://dictionary.cambridge.org/grammar/british-grammar/> — 無料のオンライン文法リファレンス。
