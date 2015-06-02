# Introduction

AIC PRAiSE (Probabilistic Reasoning As Symbolic Evaluation) is a package implementing lifted inference algorithms as symbolic evaluation, using the [AIC Expresso](https://github.com/aic-sri-international/aic-expresso) package, a symbolic evaluation package also developed by [SRI's AIC](http://www.ai.sri.com/).

In recent years several Lifted probabilistic inference algorithms have been presented in the literature. The notation used by these papers and the explanations of the algorithms are confusing at points because of several ambiguities in the notation and formalization of the language.

Inspired by Ng et al. (2008) ([PDF](http://users.cecs.anu.edu.au/~kee/prihol.pdf)), we defined a rigorous syntax and semantic for a language capable of representing the concepts of lifted inference. We also wrote software for performing common operations on this language that come up over and over in several algorithms.

In time, it became clear that most of the confusing issues in lifted probabilistic inference had little to do with probabilistic inference itself, and more with formal languages and symbolic evaluation. For example, they usually involve unification of complex terms, solving of constraints, substitution of variables by values, simplification of expressions given the context they are in, and so on. Our particular implementations go even further, with symbolic evaluation of expressions containing variables of unknown value, and lazy evaluation. None of these issues is specific to probabilistic reasoning, but to symbolic evaluation instead. For this reason, we separated the symbolic evaluation portion into Expresso, and built PRAiSE on top of it. This way, coders of other type of algorithms can benefit from Expresso, and coders for lifted probabilistic inference algorithm can be spared the details that have little to do with their task at hand.

##### Reference
K. S. Ng, J. W. Lloyd, and W. T. Uther. Probabilistic modelling, inference and learning using logical theories. Annals of Mathematics and Artificial Intelligence, 54(1-3), 2008.