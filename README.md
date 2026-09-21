# Semantic World Engine (SWE)
This repository provides a Semantic World Engine (SWE) capable of executing fully specified, closed semantic worlds, referred to as designs.

> [!IMPORTANT]
> I came back to this repo after writing my draft of the document to reflect on some of the thoughts I had. In my early days of working on this, it was clear to me that the semantics establish the meaning of the world and that it can be used to establish the correctness of the implementation. In pursuit of that, I kept making the semantic model more and more precise with the stated goal of making the semantic model itself executable, resulting in the implementation realizes the semantics faithfully. However, at this stage, even in my updated note below, I still hadn't arrived at the idea of using computable semantic primitives as the building blocks of the computable (or executable) semantic model. I was still trying to some how write a program that realizes the meaning instead of making the meaning itself the program. This is actually kind of a difficult conceptual leap to make because of the historical baggage of how programming was approached. It is once again a strange property of this solution where it doesn't invent anything new and achieves new functionality, I've seen people attempting similar things going back to [1983](https://web.cs.umass.edu/publication/docs/1983/UM-CS-1983-029.pdf). I think that everything that this solution leverages can be found in textbooks that teach software systems design but it presents them as a developer activity separate from programming. Perhaps the notion that meaning itself can be constructed in an executable form was inherently a difficult concept to accept not because it is a difficult conceptual leap but because we were all burdened by the historical baggage of how traditional programming was approached. Regardless, as I move deeper into this problem, the more I can see that it invents nothing new, it simply introduces the idea that meaning can be computable and unambiguous. In doing that it drives the automation of software development and management. It is a such a small change in the approach which results in such a large transformation of the world of software systems. With this understanding, it is clear that domain specific compression is the new invention that was necessary to make the conceptual leap of executable and unambiguous meaning a practical technique that could be used to automate the management of software systems, without it, it would have remained a theoretical solution.

> [!IMPORTANT]
> I made this repo public again after arriving at the same conclusion later. When I made this repo private after adding the note below, it was because I was still trying to understand the relationship between the semantics and the mechanics. Looking back, I had actually arrived at the right answer but I didn't trust it because I still hadn't reached complete clarity in my mind. In the end, I resolved this confusion by understanding that within the context of the semantics, the transformation is meaning being constructed. It is not a black box, it is the canonical construction of meaning in this world. The mechanics are just one possible realization of that meaning, the semantic model is the definition of its correctness. I decided to just leave it as it is without changing anything.

> [!IMPORTANT]  
> I was initially going to delete this repo but then I decided to leave it because this exercise reinforced some ideas in my brain. In trying to build the semantic world engine, I specified the semantics and then I built the state machine. Then I tried to actually realize  the state transformations and I found myself back at the implementation. Then I realized, a semantic world engine is what a program is and I had just gone in a full circle. Except here I made it more explicit the implementation realizes the meaning of the semantic world and I personally found it interesting. There are some interesting tangential ideas I got from this that I would be interested in exploring but anyway, I am just going to leave this as it is.

## Overview

The scope of the intial implementation is limited to the following:
- It contains a sepcification for a closed semantic world
- It executes the state machine specified by the design and performs the  transformations on the world
- It enforces the semantic invariants and flags state transitions that not possible
- It allows the environment to interact with the design

The specification itself is not validated. Here, validation is referring to the actual mechanical consistency off the spec. For example, does a behavior mention a semantic participant that was not defined by the design. These kinds of syntax errors can be easily flagged and I will add that validation in later.

In the future, the validation will be extended to verify the internal consistency of the design, it will check that the axioms of the semantic world are consistent with the requirements of the design and that the graphs produce a realizable internally consistent world. There is ofcourse the problem that the requirements have to be correct, so in that sense, the responsibilty keeps getting passed up the hierarchy. These problems will be tackled later and I will likely do it in the compilation phase.

I don't need to think about those things right now, this current implementation focuses on specifying the semantic world completely so that specification itself can be executed.

# Providing feedback

You can use GitHub issues to [report a bug][bug-report] or [request a feature][feature-req].

[bug-report]: https://github.com/vishalpalaniappan/semantic-world-engine/issues/new?template=bug_report.md
[feature-req]: https://github.com/vishalpalaniappan/semantic-world-engine/issues/new?template=feature_request.md
