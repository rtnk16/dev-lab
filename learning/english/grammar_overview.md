# English Grammar Overview

[日本語](grammar_overview_jp.md) · [Repository](../../README.md)

A one-page map of English sentence patterns and grammar for learners, especially Japanese speakers who learned English at school. It starts with how a sentence is built, then covers the five sentence patterns, the verb system (tense, aspect, modals, voice, mood), non-finite verb forms, clauses, the noun phrase, modifiers, and special constructions. Each item has short examples. It is a reference map, not a full grammar; see the references for depth.

Terms used below:

- **Word class (part of speech):** the category of a word, such as noun, verb, or adjective.
- **Phrase:** a group of words built around one head word, such as *the old house* (noun phrase, head *house*).
- **Clause:** a unit with its own subject and verb. *She left* is a clause; *after she left* is a clause too, introduced by *after*.
- **Sentence:** one or more clauses that stand on their own.
- **Finite verb:** a verb that shows tense and agrees with its subject (*she **works***). **Non-finite** forms (*to work*, *working*, *worked*) do not show tense by themselves.
- **S / V / O / C / M:** subject, verb, object, complement, modifier (adverbial). Japanese school grammar uses these letters for sentence patterns.

## Overall structure

```mermaid
flowchart TB
    SENT["Sentence"] --> CL["Clause<br/>(subject + finite verb)"]
    CL --> ROLES["Clause roles<br/>S / V / O / C / M"]
    ROLES --> PAT["Five sentence patterns<br/>SV, SVC, SVO, SVOO, SVOC"]
    ROLES --> PHR["Phrases fill each role"]
    PHR --> NP["Noun phrase<br/>articles, nouns, pronouns"]
    PHR --> VP["Verb phrase<br/>tense, aspect, modal, voice, mood"]
    PHR --> AP["Adjective / adverb phrase"]
    PHR --> PP["Prepositional phrase"]
    PHR --> NF["Non-finite phrase<br/>to-infinitive, -ing, past participle"]
    CL --> SUB["Subordinate clauses<br/>noun, relative, adverbial"]
    SUB -.->|"a clause can fill a role"| ROLES
    VP --> WORD["Words and word forms"]
    NP --> WORD
```

How to read it:

- Read top to bottom: a **sentence** is made of **clauses**; each clause has **roles** (S, V, O, C, M); each role is filled by a **phrase**; phrases are made of **words**.
- The five sentence patterns describe which roles a clause needs, decided mainly by the verb.
- The dotted arrow shows recursion: a whole clause can act as a subject, object, or modifier inside a bigger clause (*I know **that she left***). This is how long sentences are built.
- The verb phrase carries most of the grammar: tense, aspect, modality, voice, and mood are all marked there.

## Building blocks

### Word classes

| Class | Role | Examples |
| --- | --- | --- |
| Noun | names things, people, ideas | *book, water, Tokyo, idea* |
| Pronoun | stands for a noun phrase | *I, me, mine, myself, this, who* |
| Verb | action or state; the core of a clause | *run, be, have, seem* |
| Adjective | describes a noun | *big, happy, interesting* |
| Adverb | modifies verbs, adjectives, adverbs, clauses | *quickly, very, often, however* |
| Determiner | specifies a noun | *a, the, this, my, some, every* |
| Preposition | links a noun phrase to the rest | *in, on, at, of, with, despite* |
| Conjunction | links words or clauses | *and, but, or* / *because, if, although* |
| Interjection | stands alone, shows feeling | *oh, wow, ouch* |

- One word can belong to several classes: *I **light** a candle* (verb), *the **light*** (noun), *a **light** bag* (adjective).

### Sentence types

| Type | Function | Example |
| --- | --- | --- |
| Declarative | statement | *She lives in Osaka.* |
| Interrogative | question | *Does she live in Osaka?* |
| Imperative | command or request | *Open the window.* / *Don't be late.* / *Let's go.* |
| Exclamative | exclamation | ***What** a nice day!* / ***How** fast he runs!* |

By number of clauses:

- **Simple:** one clause. *I stayed home.*
- **Compound:** clauses joined by *and, but, or, so*. *It rained, **so** I stayed home.*
- **Complex:** a main clause plus a subordinate clause. *I stayed home **because it rained**.*

## The five sentence patterns

The five patterns (文型) are a teaching model from Onions (1904) used widely in Japan. The key idea: **the verb decides which other roles the clause needs.** Modifiers (M) such as *yesterday* or *in the park* can be added to any pattern and do not change it.

```mermaid
flowchart LR
    V["Verb"] --> Q1{"Needs an object?"}
    Q1 -->|"No"| Q2{"Needs a complement<br/>describing S?"}
    Q2 -->|"No"| P1["SV"]
    Q2 -->|"Yes"| P2["SVC<br/>S = C"]
    Q1 -->|"Yes"| Q3{"How many / what kind?"}
    Q3 -->|"One object"| P3["SVO<br/>S ≠ O"]
    Q3 -->|"Two objects"| P4["SVOO<br/>give O1 O2"]
    Q3 -->|"Object + complement"| P5["SVOC<br/>O = C"]
```

Read the chart from the verb: decide whether it takes an object, then what else it needs.

| Pattern | Test | Example | Typical verbs |
| --- | --- | --- | --- |
| 1. SV | nothing else required | *Birds **fly**.* / *He **lives** in Kobe.* | *go, come, arrive, happen, live* (+place) |
| 2. SVC | S = C | *She **is** a nurse.* / *He **looks** tired.* | *be, become, seem, look, get, turn, remain, sound* |
| 3. SVO | S ≠ O | *I **read** the book.* | most verbs: *have, like, make, see, discuss* |
| 4. SVOO | O1 (person) receives O2 (thing) | *She **gave** me a pen.* | *give, send, show, teach, buy, make, ask* |
| 5. SVOC | O = C (O is in the state C) | *They **named** the dog Pochi.* / *The news **made** me happy.* | *make, keep, leave, find, call, name, think* |

Points that often cause confusion:

- *He lives **in Kobe*** is SV: the place phrase is required by meaning but is still an adverbial (M) in the five-pattern model. Quirk et al. (1985) treat it as a separate pattern, **SVA**, and also **SVOA** (*Put the book **on the shelf***), giving seven patterns.
- SVOO can usually become SVO + preposition: *She gave a pen **to** me* (*give, send, show, teach*) / *He bought a pen **for** me* (*buy, make, cook, find*).
- SVO vs SVOC: *I found **the book easy**.* (I thought it was easy: O = C, SVOC) vs *I found **the book easily**.* (I located it: SVO + M).
- In pattern 5, C can be a noun, adjective, or non-finite form: *I saw him **cross** the road.* / *I heard my name **called**.* / *I want you **to come**.*
- *There is / are* sentences are usually treated as SV with the real subject after the verb: *There **is** a cat on the roof.*

## The verb system

```mermaid
flowchart LR
    MOD["Modal<br/>(optional)<br/>will, can, must"] --> PERF["Perfect<br/>(optional)<br/>have + -ed"]
    PERF --> PROG["Progressive<br/>(optional)<br/>be + -ing"]
    PROG --> PASS["Passive<br/>(optional)<br/>be + -ed"]
    PASS --> MAIN["Main verb"]
```

The chart shows the fixed order of auxiliaries in a verb phrase. Each optional part decides the form of the next word: a modal is followed by a base form, *have* by a past participle, progressive *be* by *-ing*, passive *be* by a past participle. With all four: *The house **might have been being painted***. Only the first word carries tense and agreement.

### Verb forms

| Form | Regular | Irregular | Used for |
| --- | --- | --- | --- |
| Base | *work* | *go* | after modals, *to*, imperatives |
| 3rd person singular present | *works* | *goes* | present with *he/she/it* |
| Past | *worked* | *went* | past tense |
| Past participle | *worked* | *gone* | perfect, passive |
| Present participle / gerund | *working* | *going* | progressive, -ing forms |

### Tense and aspect

English has two tenses marked on the verb (present, past). Future meaning uses *will*, *be going to*, and others. Combined with two aspects (perfect, progressive), this gives the twelve forms usually taught:

| | Simple | Progressive | Perfect | Perfect progressive |
| --- | --- | --- | --- | --- |
| Present | *I work* | *I am working* | *I have worked* | *I have been working* |
| Past | *I worked* | *I was working* | *I had worked* | *I had been working* |
| Future (*will*) | *I will work* | *I will be working* | *I will have worked* | *I will have been working* |

- **Simple present:** habits, facts, schedules. *Water **boils** at 100 °C.* / *The train **leaves** at 9.*
- **Present progressive:** in progress now, temporary, fixed future plans. *I**'m reading**.* / *I**'m meeting** him tomorrow.*
- **Present perfect:** past event connected to now — result, experience, continuation, completion. *I **have lost** my key* (still lost). ***Have** you ever **been** to Kyoto?* *I **have lived** here for ten years.* Not used with a finished past time: ~~*I have seen him yesterday*~~ → *I **saw** him yesterday*.
- **Past perfect:** earlier than another past point. *When I arrived, the train **had left**.*
- **Perfect progressive:** activity continuing up to a point. *I**'ve been waiting** for an hour.*
- **Stative verbs** (*know, like, belong, own*) are rarely progressive: ~~*I am knowing*~~.
- **Future forms:** *will* (prediction, decision now), *be going to* (plan, evidence), present progressive (arrangement), simple present (timetable).
- **In time and condition clauses**, use present for future: *Call me when you **arrive*** (not ~~*will arrive*~~).

### Modal verbs

Modals take a base form, have no *-s*, and form questions and negatives without *do*.

| Modal | Main meanings | Example |
| --- | --- | --- |
| *can / could* | ability, permission, possibility | *She **can** swim.* / ***Could** you help me?* |
| *may / might* | permission, possibility | *It **might** rain.* |
| *must* | obligation (speaker's), strong certainty | *You **must** stop.* / *He **must** be tired.* |
| *have to* | obligation (external) | *I **have to** work on Sunday.* |
| *should / ought to* | advice, expectation | *You **should** rest.* |
| *will / would* | future, will, habit, polite requests | ***Would** you like tea?* |
| *shall* | offers, suggestions (mostly British) | ***Shall** we go?* |
| *need, dare, had better, used to* | semi-modals | *You **had better** leave.* / *I **used to** smoke.* |

- **Negatives differ:** *must not* = prohibited; *don't have to* = not necessary.
- **Modal + perfect** talks about the past: *He **must have forgotten*** (sure), *You **should have told** me* (regret), *She **can't have seen** it* (impossible).

### Voice (active and passive)

- Passive = *be* + past participle; the object of the active becomes the subject. *The cat ate the fish.* → *The fish **was eaten** (by the cat).*
- Use it when the doer is unknown, unimportant, or obvious, or to keep the topic first.
- All tenses: *is being built*, *has been built*, *will be built*, *must be built*.
- SVOO → two passives: *I **was given** a pen.* / *A pen **was given** to me.*
- SVOC → *The dog **was named** Pochi.*
- Verbs of perception and *make* need *to* in the passive: *They made him wait.* → *He **was made to wait**.*
- *get* passive (informal, often a change): *He **got fired**.*
- Phrasal verbs keep the particle: *The meeting **was put off**.*

### Mood: subjunctive and conditionals

"Subjunctive" (仮定法) in learner grammar means using **backshifted** forms for unreal situations: past for unreal present, past perfect for unreal past.

| Type | If-clause | Main clause | Meaning | Example |
| --- | --- | --- | --- | --- |
| Zero | present | present | general truth | *If you heat ice, it **melts**.* |
| First | present | *will* + base | real future possibility | *If it **rains**, I**'ll stay** home.* |
| Second | past (*were*) | *would/could/might* + base | unreal present / unlikely future | *If I **were** rich, I **would** travel.* |
| Third | past perfect | *would have* + p.p. | unreal past | *If I **had studied**, I **would have passed**.* |
| Mixed | past perfect | *would* + base | past cause, present result | *If I **had taken** the job, I **would be** in Tokyo now.* |

- Formal *were* for all persons: *If I **were** you*.
- **Inversion without if** (formal): ***Had I known**, I would have come.* / ***Were it** not for water, …* / ***Should you** need help, call me.*
- **wish / if only / as if / It's time:** *I wish I **were** taller.* / *I wish I **had gone**.* / *He talks **as if** he **knew** everything.* / *It's time we **left**.*
- **Without:** *Without* / *But for* your help, I **would have failed**.
- **Mandative subjunctive** (base form after demand words): *I suggest that he **be** present.* / *It is essential that she **attend**.* British English often uses *should attend*.

## Non-finite forms (verbals)

```mermaid
flowchart LR
    NF["Non-finite forms"] --> INF["to-infinitive<br/>to do"]
    NF --> BARE["Bare infinitive<br/>do"]
    NF --> ING["-ing form<br/>doing"]
    NF --> PP["Past participle<br/>done"]
    INF --> F1["noun / adjective / adverb use"]
    ING --> F2["gerund (noun use)<br/>or participle (adjective / adverb use)"]
    PP --> F3["adjective / adverb use<br/>passive or completed meaning"]
```

Non-finite forms let a verb act as a noun, adjective, or adverb inside a bigger clause while keeping its own objects and modifiers.

### To-infinitive

- **Noun use:** ***To learn** languages is fun.* → usually ***It** is fun **to learn** languages.* / *I want **to go**.*
- **Adjective use** (after a noun): *I have nothing **to do**.* / *a house **to live in***.
- **Adverb use:** purpose *I came **to see** you*; cause of feeling *I'm glad **to meet** you*; result *He grew up **to be** a doctor*; judgment *He must be rich **to buy** that*.
- **Sense subject:** *It is easy **for me** to swim.* / *It is kind **of you** to help* (with adjectives describing a person).
- ***wh-* + to:** *I don't know **what to say** / **how to swim***.
- **Too / enough:** *too tired **to walk*** / *old enough **to drive***.
- **Perfect / passive:** *He seems **to have been** ill.* / *I want **to be invited***.

### Bare infinitive

- After modals and *do*: *I **can swim***.
- After causative verbs: *make / let / have* + O + base: *She **made** me **cry**.* / ***Let** me **know**.*
- After perception verbs: *see / hear / feel / watch* + O + base (whole action) or *-ing* (in progress): *I saw him **cross** / **crossing** the road.*
- *help* + (to) base; *had better*, *would rather* + base.

### Gerund (-ing as noun)

- Subject, object, complement, or object of a preposition: ***Swimming** is fun.* / *I enjoy **reading**.* / *Thank you for **coming**.*
- Subject of the gerund: *I don't mind **his / him** smoking.*
- Common fixed phrases: *be used to **-ing***, *look forward to **-ing***, *It's no use **-ing***, *There's no **-ing***, *feel like **-ing***, *cannot help **-ing***.

### To-infinitive or gerund after verbs

| Pattern | Verbs |
| --- | --- |
| to-infinitive only | *want, hope, decide, plan, promise, refuse, expect, manage, afford* |
| gerund only | *enjoy, finish, mind, avoid, give up, practice, suggest, consider, deny, miss, admit* |
| both, same meaning | *begin, start, like, love, hate, continue* |
| both, different meaning | *remember / forget* (to = future task, -ing = past memory), *stop* (*stop to smoke* = to smoke; *stop smoking* = quit), *try* (to = attempt; -ing = experiment), *regret* |

- Tip: to-infinitives often point forward (not yet done), gerunds often point to something real or already happening.

### Participles

- **As adjectives:** *-ing* = active/causing; past participle = passive/experiencing. *a **boring** film* / *a **bored** student*; *a **broken** window*; *the man **standing** there*; *a car **made** in Japan*.
- **SVC / SVOC:** *He sat **reading**.* / *I kept you **waiting**.* / *I had my hair **cut**.*
- **Participial constructions** (adverbial, formal/written):
  - ***Walking** along the street, I met Tom.* (= When I was walking …)
  - ***Written** in easy English, the book is popular.* (passive)
  - ***Having finished** my work, I went home.* (earlier action)
  - ***Not knowing** what to do, she cried.* (negative)
  - **Independent:** ***The weather being** fine, we went out.* (own subject)
  - **With:** *He listened **with his eyes closed**.*
  - Fixed: *Generally speaking*, *Judging from*, *Considering*.
- **Dangling participle** (error): ~~*Walking along the street, a dog barked at me.*~~ — the implied subject must match the main subject.

### Causative verbs

| Verb | Pattern | Meaning |
| --- | --- | --- |
| *make* | O + base | force |
| *let* | O + base | allow |
| *have* | O + base / O + p.p. | arrange; get something done |
| *get* | O + to-inf / O + p.p. | persuade; get something done |

*I **had** my car **repaired**.* / *I **got** him **to help** me.* / *She **had** her bag **stolen*** (experience).

## Clauses and conjunctions

### Coordinating conjunctions

- *and, but, or, so, for, nor, yet* join equal units. Correlative pairs: *both A and B*, *either A or B*, *neither A nor B*, *not A but B*, *not only A but (also) B*, *B as well as A*.
- Imperative + *and / or*: *Hurry up, **and** you'll catch the bus. / **or** you'll miss it.*

### Noun clauses

Act as S, O, or C.

- ***that*:** *I think (**that**) he is right.* / ***It** is true **that** she left.* / *The fact **that** …* (appositive).
- ***whether / if*:** *I don't know **whether / if** he will come.* (*if* not as subject or after prepositions)
- **Indirect questions** (statement word order): *Do you know **where she lives**?* (not ~~*where does she live*~~)
- ***what* and *-ever*:** ***What** he said is true.* / *Take **whatever** you like.*

### Relative clauses

Modify a noun (the **antecedent**).

| Antecedent | Subject | Object | Possessive |
| --- | --- | --- | --- |
| person | *who / that* | *who(m) / that / (omitted)* | *whose* |
| thing | *which / that* | *which / that / (omitted)* | *whose / of which* |

- *The man **who called** you is my uncle.* / *The book (**that**) I bought is good.* / *a girl **whose** father is a pilot*.
- Object relatives can be omitted; subject ones cannot (except after *there is* in speech).
- ***that* preferred** after superlatives, *all, the only, the first*, *something*: *the best film **that** I've seen*.
- **Preposition + relative:** *the house **in which** I live* = *the house (**which**) I live **in***. Not ~~*in that*~~.
- **Relative adverbs:** *where* (place), *when* (time), *why* (reason), *how* (manner; *the way* or *how*, not both). *the town **where** I was born* / *the day **when** we met*.
- **Restrictive vs non-restrictive:** with commas the clause adds extra information and cannot use *that*. *My brother, **who** lives in Paris, is a chef.* (I have one brother.) *Which* can refer to a whole clause: *He passed, **which** surprised us.*
- ***what*** = "the thing(s) that" and has no antecedent: *This is **what** I want.*
- **Compound relatives:** *whoever, whatever, whichever* — also concession: ***Whatever** happens, I'll go.*
- **Pseudo-relatives:** *as, than, but*: *such books **as** you need*.

### Adverbial clauses

| Meaning | Conjunctions | Example |
| --- | --- | --- |
| Time | *when, while, before, after, until, since, as soon as, once, by the time* | ***As soon as** I got home, it rained.* |
| Reason | *because, since, as, now that* | ***Since** you're here, let's start.* |
| Condition | *if, unless, provided (that), as long as, in case* | ***Unless** you hurry, you'll be late.* |
| Concession | *although, though, even if, even though, while, whereas* | ***Although** it was cold, we swam.* |
| Purpose | *so that, in order that, in case, lest* | *Speak up **so that** everyone can hear.* |
| Result / degree | *so … that, such … that* | *It was **so** hot **that** I couldn't sleep.* |
| Manner / comparison | *as, as if, as though, like* (informal) | *Do **as** I say.* |

- *because* answers *why*; *so* gives the result; *although* and *but* are not used together.
- Concession with inversion: ***Young as** he is, he is wise.*

### Reported speech

- Shift tense back one step when the reporting verb is past: *"I am tired."* → *He said (that) he **was** tired.* *am→was, did→had done, will→would, can→could*.
- Change pronouns and time/place words: *now→then, today→that day, here→there, tomorrow→the next day, ago→before*.
- No shift needed if still true: *She said she **likes** sushi.*
- Questions → *asked if / wh-* + statement order: *He asked me **where I lived***.
- Commands → *told / asked + O + to*: *She told me **to wait**.*

## The noun phrase

### Nouns

- **Countable:** *a book, two books*. **Uncountable:** *water, information, advice, furniture, news, homework* — no *a*, no plural; count with units: *a piece of advice*, *a glass of water*.
- Some nouns are both, with different meanings: *a paper* (newspaper) / *paper*; *a glass* / *glass*; *an experience* / *experience*.
- **Collective nouns:** *family, team, police* (*police* is always plural; *family* can take singular or plural in British English).
- **Possessive:** *Tom's bag*, *the girls' room*, *the roof **of** the house* (things usually with *of*).
- Irregular plurals: *children, men, feet, mice, sheep, data* (formal plural).

### Articles

```mermaid
flowchart TB
    N["Noun"] --> K{"Does the listener know<br/>which one?"}
    K -->|"Yes: already mentioned, unique,<br/>defined by context"| THE["the"]
    K -->|"No"| C{"Countable singular?"}
    C -->|"Yes"| A["a / an"]
    C -->|"No: plural or uncountable"| Z["no article<br/>(or some)"]
```

Start at the noun and ask whether the listener can identify it.

- ***a / an*** by sound: *an hour*, *a university*.
- ***the*** for unique things and fixed cases: *the sun*, *the world*, *the piano* (play an instrument), *the first*, superlatives, *the Pacific*, *the United States*, *the rich* (= rich people).
- **No article** for general plurals and uncountables (*Dogs are loyal*, *I like music*), meals, most countries and cities, and institutions used for their purpose: *go to **school** / **bed** / **church***, *by **bus***.
- Generic singular: ***The** tiger is endangered.* / ***A** tiger is a cat.*

### Pronouns

| Subject | Object | Possessive det. | Possessive pron. | Reflexive |
| --- | --- | --- | --- | --- |
| I | me | my | mine | myself |
| you | you | your | yours | yourself / yourselves |
| he | him | his | his | himself |
| she | her | her | hers | herself |
| it | it | its | — | itself |
| we | us | our | ours | ourselves |
| they | them | their | theirs | themselves |

- **Singular *they*** for one person of unknown or unstated gender: *Someone left **their** umbrella.*
- **Uses of *it*:** weather, time, distance (*It's raining*); dummy subject or object for a later clause (*It is hard to say* / *I find **it** hard to say*); cleft (below).
- ***one*** replaces a countable noun: *I lost my pen, so I bought a new **one***.
- **Indefinite:** *some/any-, every-, no- + body/one/thing*. *other / another / the other / others / the others*: *One is red, **the other** is blue.*

### Determiners and quantifiers

| With countable | With uncountable | With both |
| --- | --- | --- |
| *many, few, a few, several, each, every, both* | *much, little, a little* | *some, any, no, all, most, a lot of, plenty of, enough* |

- *a few / a little* = some (positive); *few / little* = hardly any (negative).
- *some* in positive sentences and offers; *any* in negatives and questions, or "it doesn't matter which".
- *each* (individually) / *every* (all, as a group) take a singular verb. *all / both / either / neither*: *Neither answer **is** correct.*

### Agreement

- Verb agrees with the head of the subject: *The box of apples **is** heavy.*
- *A and B* = plural; *either A or B / neither A nor B / not only A but B* = agree with B; *A as well as B* = agree with A.
- *The number of* + plural → singular; *A number of* → plural.
- *Every / each* + singular; *one of the* + plural noun + singular verb.

## Modifiers

### Adjectives

- **Attributive** (*a **happy** child*) and **predicative** (*The child is **happy***). Some are only predicative: *afraid, alive, asleep, alone*.
- After *-thing/-one/-body*: *something **cold***.
- **Order:** opinion → size → age → shape → colour → origin → material → purpose + noun: *a **lovely small old round red Italian wooden** dining table* (more than three is rare).

### Comparison

| Form | Rule | Example |
| --- | --- | --- |
| *-er / -est* | one syllable, many two-syllable in *-y* | *tall, taller, tallest*; *happy, happier* |
| *more / most* | longer words, *-ful, -less, -ous, -ing* | *more beautiful, most careful* |
| irregular | | *good/well–better–best*, *bad–worse–worst*, *many/much–more–most*, *little–less–least*, *far–farther/further* |

- **Equality:** *as … as* / *not as (so) … as*; *twice as big as*.
- **Comparative:** *taller **than***; intensifiers *much / far / even / a lot* + comparative.
- **Superlative:** *the tallest **in** the class / **of** all*; *one of the best players*.
- **Patterns:** ***The more**, **the better**.* / *Prices are getting **higher and higher**.* / *No other mountain in Japan is **as high as** Fuji* (= superlative meaning). / *He is **no more** a fool **than** I am.*
- Latin comparatives use *to*: *superior **to***, *prefer A **to** B*.

### Adverbs

- **Kinds:** manner (*quickly*), place (*here*), time (*yesterday*), frequency (*always, usually, often, sometimes, rarely, never*), degree (*very, quite, too*), sentence adverbs (*fortunately, however*).
- **Position:** frequency adverbs go before the main verb, after *be* and the first auxiliary: *She **always** walks.* / *She is **always** late.* / *I have **never** seen it.*
- Usual end order: manner → place → time: *He worked **hard there yesterday***.
- Look-alikes: *hard* (with effort) / *hardly* (almost not); *late / lately*; *near / nearly*; *high / highly*.
- ***very*** vs ***much***: *very* + adjective/adverb; *much* + comparative or with past participles of verbs: *much better*.

### Prepositions

- **Time:** *at* 7 o'clock / noon; *on* Monday / May 5; *in* May / 2026 / the morning. *for* (length) vs *during* (which period); *by* (deadline) vs *until* (continuation); *since* (starting point).
- **Place:** *at* (a point), *on* (a surface), *in* (inside an area or space).
- **Other:** *by* (agent, means), *with* (tool, accompaniment), *of* (belonging, part), *for* (purpose, benefit), *about*, *despite*, *instead of*, *because of*.
- **Phrasal verbs** (verb + particle): *give up, look after, put off, turn on*. With a pronoun object and a separable verb, put the pronoun in the middle: *turn **it** on* (not ~~*turn on it*~~).

## Questions, negation, and other constructions

### Questions

- **Yes/no:** auxiliary first; use *do* if there is none: ***Do** you like it?* / ***Have** you finished?*
- ***Wh-* questions:** *what, who, which, whose, where, when, why, how* (+ *many/much/long/often*). Subject questions need no *do*: ***Who** broke it?* vs ***Who** did you see?*
- **Tag questions:** opposite polarity, matching auxiliary: *You're coming, **aren't you**?* / *Let's go, **shall we**?* / *Open it, **will you**?*
- **Negative questions and answers:** answer by the fact, not by agreement: *Don't you like it?* — ***No**, I don't.* (= "Right, I don't like it." Japanese *はい* here maps to English *No*.)

### Negation

- *not*, *never*, *no*, *none*, *nothing*, *neither*, and near-negatives *hardly, scarcely, seldom, rarely, few, little*.
- **Partial negation:** *not all / not always / not every / not both* = "not every case". *Not all students passed.* **Total negation:** *None of them passed.* / *I don't like **either**.*
- No double negatives in standard English: ~~*I don't know nothing*~~.
- **Negatives without *not*:** *the last person to lie*, *far from easy*, *anything but easy*, *fail to*.

### Inversion

- After negative or restrictive words at the front: ***Never have I** seen such a thing.* / ***Not only did he** come, but…* / ***Hardly had I** arrived **when** it started raining.* / ***Only then did I** realize it.*
- *So / Neither + auxiliary + subject*: *"I'm tired." "**So am I**." / "**Neither do I**."*
- Place or direction at the front (with *be* / motion verbs): ***Here comes** the bus.* / ***On the hill stands** a castle.*
- Conditional inversion (see Mood).

### Emphasis and focus

- **Cleft sentence:** ***It was** Tom **that / who** broke the window.* — puts one element in focus.
- **Pseudo-cleft:** ***What I need is** a rest.*
- **Emphatic *do*:** *I **do** like it.* / ***Do** come in.*
- **Fronting:** ***This book** I really like.*

### Ellipsis and substitution

- Omit repeated words: *I can swim and (I can) dive.* / *"Are you coming?" "Yes, I **am**."*
- In adverbial clauses with the same subject + *be*: *While (I was) **in Paris**, I met her.* / *If (it is) **necessary**, call me.*
- Substitution: *I think **so**. / I hope **not**.* / *He runs faster than I **do***.

### Apposition and insertion

- *My friend **Ken** lives here.* / *Tokyo, **the capital of Japan**, is huge.*
- Inserted comments: *He is, **I believe**, honest.*

### Noun-centred (nominal) style

- Formal English often uses nouns where Japanese or casual English uses verbs: *His **arrival** surprised us* (= *That he arrived …*). *A **few minutes' walk** brought us to the park* (inanimate subject = "it took us a few minutes …"). Reading these as hidden clauses helps translation.

## References

These are standard grammar references. They were not opened online while writing this note; the descriptions above follow their widely taught content.

- Randolph Quirk, Sidney Greenbaum, Geoffrey Leech, Jan Svartvik, *A Comprehensive Grammar of the English Language*, Longman, 1985 — source of the seven clause patterns (SV, SVO, SVC, SVA, SVOO, SVOC, SVOA).
- Rodney Huddleston, Geoffrey K. Pullum, *The Cambridge Grammar of the English Language*, Cambridge University Press, 2002 — modern analysis of tense, aspect, mood, and clause types.
- Michael Swan, *Practical English Usage*, 4th edition, Oxford University Press, 2016 — learner-oriented usage reference.
- C. T. Onions, *An Advanced English Syntax*, 1904 — origin of the five-pattern model used in Japanese school grammar.
- Cambridge Dictionary, "English Grammar Today": <https://dictionary.cambridge.org/grammar/british-grammar/> — free online grammar reference.
