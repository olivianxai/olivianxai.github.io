---
title: "Pick Your Formalism: Toward Principled Formal Language Selection"
date: 2026-12-05
permalink: /posts/2026/12/05/formalism_selection
tags:
  - Formal Methods
  - AI
---
As autoformalization gains traction, one question remains largely unaddressed: how do we know whether a given formal language is the right fit for a given use case? New autoformalization benchmarks rarely explain why they chose their target formal language over the alternatives. They don't strictly have to, since a benchmark's purpose is to measure how well models translate natural language into the chosen formal language. The trouble starts when LLMs take over more of the autoformalization process. LLMs are trained on nearly all openly available data, including the benchmark datasets themselves. As a result, they become better at formalizing into the languages those benchmarks use than into any others. When given a choice, they also tend to default to those languages without question, a point we return to later. Is that how it should be?

We first ran into this question while autoformalizing legal documents. We chose SMT-LIB as our target language because of its built-in numeric handling and its support for Minimal Correction Subsets (MCS). We saw these as the key to making legal interpretation truly human-in-the-loop rather than an afterthought. Even so, people often questioned our choice, because most work on formal legal reasoning uses Prolog. Our reasoning was clear to us because we knew where the project was heading, but this kind of second-guessing seems common in the field. When one of our students presented his Prolog-based project to a senior researcher, the researcher remarked that it would be better off using SMT, without saying why. This made us curious enough to look for guidance on choosing among formal languages. We found very little, and we believe there are several reasons for that.

### 1. Community Tradition

This is probably the biggest factor, as the anecdote above suggests. When most work in an area uses a particular formal language, especially the foundational work, follow-up research tends to do the same, and newcomers move in the same direction. Over time, most researchers in the field settle on a small set of familiar formalisms. Formal methods are hard to master, so switching from one formal language to another is costly. A researcher who works in a language different from the majority also finds it harder to communicate with peers. Eventually, the early pioneers' choice becomes the consensus. As long as it keeps working, the overhead of considering an alternative seems too high to justify.

### 2. Mindset

This insight came from a conversation with a logician who is a friend of our lab. When I asked whether he knew of any guide for selecting the best-fit formalism, he replied: "Why would you expect such a guide to exist? Why not formalize in one language that they are familiar with first, and if it stops working, switch to another?" I could list many reasons why that isn't the preferred approach, such as formalizing and then re-formalizing is expensive, so are the maintenance and the errors that come with it. For example, suppose a domain's cases later turn out to need defeasible reasoning, but they were formalized in a language with no native support for it. Those cases would have to be re-formalized, and the need would probably only become clear after the resulting mistakes had already done serious damage. Still, his answer reveals the underlying mindset: as long as it works, we'll deal with problems when they come up.

### 3. Formal Methods Education

This conclusion comes from a 2020 expert survey [1]. The survey's 170 formal methods experts broadly agreed that "the top three barriers stem from education, software tools, and the industrial environment." I don't come from a formal methods background myself. I came to it through neuro-symbolic methods, which my advisor introduced me to, and I took a formal methods course to understand them better. The education barrier resonated with me because formal methods is not a required course in many, probably even most computer science programs, therefore, many students never encounter it. Because it's an elective, it mostly attracts students who already know something about the field and want to go deeper into a particular area. A systematic introduction to and comparison of formal languages therefore seems unnecessary. People inside the field already know what each language can and can't do, and people outside it have little reason to learn the differences.

These are the three main reasons we've found it so hard to locate systematic introductions to and comparisons of even the mainstream formal languages, such as SMT-LIB, Prolog, ASP, and Datalog.

Below, I summarize the existing work that we found touches on this question.

Very little work has explored using LLMs to adaptively choose among several candidate formal languages; the main examples are [2] and [3]. We see two weaknesses in both.

### 1. Selection Criteria

Both works give the LLM its selection criteria through the prompt. These criteria are shallow. They usually contain only a short description of each candidate language and a mention of its common use cases. It's also unclear how much the criteria actually affect which language the model picks, because both works evaluate on existing autoformalization benchmarks that the LLMs were almost certainly trained on.

### 2. Benchmark Datasets

Both [3] and [4] rely on existing autoformalization benchmarks. That's understandable, since building a benchmark dataset is very labor-intensive. As noted earlier, though, LLMs have already been trained on these benchmarks. So it's nearly impossible to tell what drives a model's choice of formal language. It could come from what the model saw in training, or from the language characteristics described in the prompt. To be fair, [3] does evaluate on a combination of several prior benchmarks and shows that performance varies across LLMs. In our view, this still doesn't settle where the performance gaps come from. The models might be recalling benchmark data they memorized. Or they might be reasoning about the language characteristics in the prompt, which would also show that those descriptions actually help.

### 3. Conceptual Gaps

We also see broader gaps in these works. First, their descriptions of the candidate formal languages stay at the surface, and they never compare the languages systematically. Second, we believe they mix up different layers of formalism. For example, [3] asks the models to choose among FOL, LP, and SAT, and [4] asks the models to choose among LP, FOL, CSP and SMT. These overlap heavily, and the information in the paper doesn't untangle them. They share logical foundations, their core algorithms overlap, and in modern practice they often blend together. LP (instead of a specific LP such as Prolog), CSP and SAT are also usually seen as frameworks or paradigms rather than "languages." This confusion led us to step back and ask what "formalism" itself should mean. 



## Conclusion

To this, we propose some future directions that we think future work in this field should focus on -

### 1. Untangle Different Layers of "Formalism"

Any work on formalism selection should first decide what it means by "formalism" and then choose its candidates to match. One option is to compare formalisms at the language level. In that case, the comparison should cover formal languages such as ASP, FOL, SMT-LIB (used for knowledge representation), and Prolog, and it should cover the overlaps among them as well as the differences. Another option is to compare at the encoding level. There the question is whether a problem is better solved when encoded as, say, SAT or CSP, closer to what [2] does. Mixing these layers in one comparison leads to confusion and can produce misleading conclusions.

### 2. Deeper and More Systematic Comparisons Among Formal Language

As noted several times above, existing work compares formal languages using only shallow descriptions. That is likely why it ends up conflating different layers of formalism. A more useful comparison should first separate these layers and then compare candidates within each layer along clearly defined dimensions. We propose three layers: the language layer, the encoding layer, and the solver/tooling layer. At the language layer, discuss what can be expressed, and how naturally; at the encoding layer, discuss how a problem is formulated for solving; at the solver/tooling layer, discuss what the surrounding systems can do. 


## Final Remarks

As LLMs take on a larger role in autoformalization, the choice of target formal language can no longer be left to whatever the training data happens to favor. Existing work on adaptive formalism selection is a promising start. However, it relies on shallow descriptions of the candidate languages, evaluates on benchmarks the models have likely already seen, and mixes different layers of formalism in a single comparison. We argue that progress requires a clearer definition of what is being selected: a language, an encoding, or a toolchain. Within each layer, candidates should be compared systematically, covering their overlaps as well as their differences. Only then can we tell whether a model chose a formalism because it fits the problem, or simply because it is the one the model has seen most often. We are currently working on a paper on this topic, so please stay tuned.

### References

[1] Garavel, H., Ter Beek, M. H., & Van De Pol, J. (2020, August). The 2020 expert survey on formal methods. In International Conference on Formal Methods for Industrial Critical Systems (pp. 3-69). Cham: Springer International Publishing.

[2] Hurley, B., Kotthoff, L., Malitsky, Y., & O’Sullivan, B. (2014, May). Proteus: A hierarchical portfolio of solvers and transformations. In International Conference on Integration of Constraint Programming, Artificial Intelligence, and Operations Research (pp. 301-317). Cham: Springer International Publishing.

[3] Wang, X., Yang, H., Cheng, F., & Liu, F. (2025). Adaptive selection of symbolic languages for improving llm logical reasoning. arXiv preprint arXiv:2510.10703.

[4] Xu, L., Beckmann, P., Valentino, M., & Freitas, A. (2026, March). Adaptive llm-symbolic reasoning via dynamic logical solver composition. In Proceedings of the 19th Conference of the European Chapter of the Association for Computational Linguistics (Volume 1: Long Papers) (pp. 1187-1208).

------