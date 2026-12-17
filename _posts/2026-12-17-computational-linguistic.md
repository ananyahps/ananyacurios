---
layout: post
title:  "computational linguistics - an overview"
permalink: /computational-linguistics/
gallery_limit: 7
---

This article was originally published in the [Newton South STEM Journal](https://sites.google.com/newton.k12.ma.us/nshs-stem-journal/home?authuser=0).

You may have heard of a field called linguistics; ergo, the study of language. It encompasses everything about the way we talk, sign, communicate, and pass on information to another. You may also imagine it as a field relatively separate from mathematics, and definitely far, far away from computer science. As it turns out, however, they may not be so different after all.

You see, all of our language can be represented through numbers, whether it be sentence structure, phonetics, syntax, or more. And when we represent these creations through mathematics, we are able to create computational structures and programs that make up the basis of closed captions, large-language models, spell-check, or the spam filter in your inbox. 

This field of mathematics is called computational linguistics, and it ties into many different disciplines, including applications in neuroscience, psychology, computer science and math (of course), but surprisingly also things like anthropology, helping researchers analyze how languages evolve, spread across cultures, and reflect human history.

{% include break.html %}

So how do computers turn our words into numbers? 

One example is something called a Word Embedding Model. This model is used to define semantic relationships, or the correlations between different words in a text corpus, or a linguistic dataset. IT works by categorizing words in relation to their neighbors. For instance, in the sentence “the quick brown fox jumps over the lazy dog”, a WEM would store the word ‘fox’ in relation to its context, which are ‘brown’ and ‘jumps over the lazy dog’. 

This eventually results in a map where one can explore the semantic ‘closeness’ between different words. ‘Coffee’ is closer to ‘tea’ even though ‘Toffee’ is spelled closer to ‘Coffee’. It is important to note here that computers don’t have an innate understanding of the meaning of the word ‘coffee’ like us humans do, but they’re able to map the connections between the different words in terms of numbers and probabilities.

There are two main algorithms for WEMs: [GloVe](https://arxiv.org/html/2507.18103v1), a machine learning algorithm produced by the Stanford University NLP lab, and its predecessor, [Word2Vec](https://www.geeksforgeeks.org/python/python-word-embedding-using-word2vec/), a model based on neural networks that was originally developed by Tomas Mikolov and others from Google in 2013. 


There are other uses for understanding semantic relationships. For instance, your next-word predictor in an email or the spell-check in a Word doc also relies on the connections within words. For instance, if you spell the word ‘reliance’ as ‘relaince’, computational linguistics can be used to determine what you most likely wanted to say that you misspelled. The next-word or next-phrase predictor in your email is built on the analysis of thousands of other emails, which are then used as a corpus to predict what you are trying to say next. As you can probably guess, this also happens to be the basis of large-language models like ChatGPT, Gemini, Claude, or DeepSeek.

Whatever predispositions you may have towards math, I think we can all agree that the field of linguistics shows us that even our most poetic words have a little bit of algebra hiding underneath.

{% include break.html %}

References

Ahmad, H. (2022, March 25). Applications of Computational Linguistics. ResearchGate. <https://www.researchgate.net/publication/359454389_Applications_of_Computational_Linguistics>

Johnson, J., Julia Flanders, & Sarah Connell. (n.d.). Introduction to word embedding models. Women Writers Vector Toolkit. Retrieved December 9, 2026, from <https://www.wwp.northeastern.edu/lab/wwvt/resources/introduction/index.html>

Schubert, L. (2014). Computational linguistics (Stanford Encyclopedia of Philosophy). Stanford.Edu. <https://plato.stanford.edu/entries/computational-linguistics/>

Trishan Panch. (2026, November 5). What is computational linguistics? HSPH. Harvard T.H. Chan School of Public Health. <https://hsph.harvard.edu/advanced-learning-academy/news/computational-linguistics/>

University at Buffalo. (2025). What is Linguistics? Arts-Sciences.Buffalo.Edu. <https://arts-sciences.buffalo.edu/linguistics/about/what-is-linguistics.html>

