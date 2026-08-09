---
layout: post
title: "Functional Programming: Category Theory: TypeScript"
date: 2026-08-01
math: true
---

# Functional Programming: Category Theory: TypeScript

## Introduction

This article will go through the categorical modelling of functions in programming as data transformations, with an example of applying the model to TypeScript.

### Another generalization of functions

While lambda calculus tried to generalize functions to apply to computation by reducing it to syntactic machinations, category theory generalizes functions by reducing its intensional[^1] definition: a function is a mapping between two sets (such that...), often drawn as an arrow between two circles with points in the circles symbolizing elements; a morphism in a category of objects is an arrow between two objects.

### Definitions

#### Categories

A **category** $\mathcal C$ consists of:

- a collection of **objects** $A,B,C,\ldots$,
- a collection of **morphisms** $f$ between objects, with a **domain** object and **codomain** object for every morphism, written $f : A \to B$
- an associative operation of **composition** for morphisms with compatible domain and codomain: if $f : A \to B$ domain is the same object as codomain of $g : B \to C$ then they compose to give morphism $g \circ f : A \to C$. Associativity means $h \circ (g \circ f) = (h \circ g) \circ f$ for all compatible morphisms, so brackets may be omitted.
- for every object $A$, there is an **identity morphism** $\operatorname{id}_A : A \to A$ such that $f \circ \operatorname{id}_A = f$ and $\operatorname{id}_A \circ g = g$ for all compatible morphisms.

A morphism is sometimes also called an **arrow**.

## Application to programming

We will construct layers of categories, from the idea of treating data types as objects and processes on those data as morphisms.

First, let's start with some processes we want to include as arrows. Say we have a data transform like an OCR:

$$
\operatorname{ocr} \colon \mathsf{Pdf} \to \mathsf{Json}.
$$

To define this as a category we need a have at least $\mathsf{Pdf}$ and $\mathsf{Json}$ as types. Then if we have another process that creates text from a JSON value: 

$$
\operatorname{select} \colon \mathsf{Json} \to \mathsf{Text}.
$$

Call the types/objects defined so far, from the need to define the processes/arrows, *primitive objects* and transformations defined so far as *primitive arrows*. 

Note that now we can compose:

$$
\operatorname{select} \circ \operatorname{ocr}
  \colon \mathsf{Pdf} \to \mathsf{Text}.
$$ 

such finite sequences of composable morphisms we call a *path*.

## Global elements

When we want to consider an element of an object, while keeping a categorical viewpoint, a global element is a a morphism from a specially chosen *unit type* $1$ to its type. 

Hence applying the previous path to a PDF file is: 

$$
\operatorname{select}
  \circ \operatorname{ocr}
  \circ \operatorname{file}
  \colon \mathbf{1} \to \mathsf{Text}.
$$

## Multiple Arguments

If the operator has more than one input, let's say an LLM-style transformation that takes a $\mathsf{Prompt}$ and $\mathsf{Pdf}$ to return $\mathsf{Text}$. One way to model this is with currying, but I will apply this to TypeScript which doesn't have an ergonomic way to do unordered applications of curried functions[^2], so instead we'll model more closely to TypeScript semantics by having a single input object which has labelled data types:

$$
\operatorname{llm} \colon \mathsf{LLMInput} \to \mathsf{Text}
$$

where we use the labels for the names of the projections

$$
\operatorname{prompt} \colon \mathsf{LLMInput} \to \mathsf{Text}
\qquad
\operatorname{document} \colon \mathsf{LLMInput} \to \mathsf{Pdf}
$$

This is somewhat unsatisfactory on its own, since there's no constructor given global elements $\mathbf{1} \to \mathsf{Text}$ and $\mathbf{1} \to \mathsf{Pdf}$. To talk about such constructors we'll construct a higher category.

## Higher Category

So far we have a (finite) set of morphisms, and their input and output objects which we model as some labelled set of primitive objects and their projections.

Sets are themselves a category, with the traditional mathematical functions betweeen them being their morphisms. If we call the 'base' category we just defined $\mathcal C$, then we consider the category of sets of morphisms referred to as "hom-sets".

The set of morphisms between two objects $A$ and $B$ are written as $\mathbf{Hom}(A, B)$.

Every global element of object $A$ is an element of the object $\mathbf{Hom}(\mathbf{1}, A)$, which we shorthand as $\Gamma (A)$.



## Footnotes
[^1]: Intensional: without reference to its internals.
[^2]: Treating `(String) => (File) => (String)` as `(File) => (String) => (String)` needs explicit type transformation in TypeScript, which is annoying.
