---
title: The OntoLex Module for Morphology
editor:
- name: Christian Chiarcos
  companyURL: https://www.uni-augsburg.de/de/fakultaet/philhist/professuren/angewandte-computerlinguistik/
  company: Applied Computational Linguistics, University of Augsburg, Germany
- name: Maxim Ionov
  company: University of Zaragoza
  companyURL: https://www.unizar.es/
- name: John P. McCrae
  companyURL: https://www.universityofgalway.ie/
  company: University of Galway
- name: Matteo Pellegrini
  companyURL: https://www.surrey.ac.uk/
  company: University of Surrey
author:
- name: Julia Bosque-Gil
  companyURL: https://www.unizar.es/
  company: University of Zaragoza
- name: Thierry Declerck
  companyURL: https://www.dfki.de/web
  company: DFKI
- name: Jesse De Does
  companyURL: https://ivdnt.org/
  company: Institute for the Dutch Language
- name: Katrien Depuydt
  companyURL: https://ivdnt.org/
  company: Institute for the Dutch Language
- name: Katerina Gkirtzou
  companyURL: https://www.ilsp.gr/en/
  company: Institute for Language and Speech Processing, Greece
- name: Fahad Khan
  companyURL: https://www.ilc.cnr.it/
  company: Institute for Computational Linguistics, Italy
- name: Penny Labropoulou
  companyURL: https://www.ilsp.gr/en/
  company: Institute for Language and Speech Processing, Greece
- name: Stefania Racioppa
  companyURL: https://www.dfki.de/web
  company: DFKI
- name: James K. Tauber
  company: FAU Erlangen-Nürnberg
  companyURL: https://www.fau.eu/
- name: Bettina Klimek
  company: InfAI, University of Leipzig
  companyURL: https://www.infai.org/
date: 2024-12-03
---

<!-- Ontology header metadata, emitted as RDFa into the generated morph.ttl -->
<div about="http://www.w3.org/ns/lemon/morph" typeof="owl:Ontology" hidden="hidden">
<meta property="rdfs:label" content="The OntoLex Module for Morphology" lang="en" />
<meta property="dcterms:title" content="The OntoLex Module for Morphology" lang="en" />
<meta property="dcterms:description" content="The OntoLex Morphology module (morph) extends the OntoLex-Lemon core model with classes and properties for the morphological decomposition of lexical entries and forms, and for the representation of morphological rules and inflection classes." lang="en" />
<meta property="dcterms:creator" content="Julia Bosque-Gil" xml:lang="" lang="" />
<meta property="dcterms:creator" content="Thierry Declerck" xml:lang="" lang="" />
<meta property="dcterms:creator" content="Jesse De Does" xml:lang="" lang="" />
<meta property="dcterms:creator" content="Katrien Depuydt" xml:lang="" lang="" />
<meta property="dcterms:creator" content="Katerina Gkirtzou" xml:lang="" lang="" />
<meta property="dcterms:creator" content="Fahad Khan" xml:lang="" lang="" />
<meta property="dcterms:creator" content="Penny Labropoulou" xml:lang="" lang="" />
<meta property="dcterms:creator" content="Stefania Racioppa" xml:lang="" lang="" />
<meta property="dcterms:creator" content="James K. Tauber" xml:lang="" lang="" />
<meta property="dcterms:creator" content="Bettina Klimek" xml:lang="" lang="" />
<meta property="dcterms:contributor" content="Christian Chiarcos" xml:lang="" lang="" />
<meta property="dcterms:contributor" content="Maxim Ionov" xml:lang="" lang="" />
<meta property="dcterms:contributor" content="John P. McCrae" xml:lang="" lang="" />
<meta property="dcterms:contributor" content="Matteo Pellegrini" xml:lang="" lang="" />
<link rel="dcterms:publisher" resource="http://www.w3.org/community/ontolex" />
<meta property="dcterms:rights" content="CC-Zero" />
<link rel="cc:license" resource="https://creativecommons.org/publicdomain/zero/1.0/" />
<link rel="rdfs:seeAlso" resource="https://www.w3.org/community/ontolex/" />
<link rel="owl:imports" resource="http://www.w3.org/ns/lemon/ontolex" />
<link rel="owl:imports" resource="http://www.w3.org/ns/lemon/vartrans" />
</div>

<section id="abstract">

 This document describes the morphology module of the Lexicon Model for Ontologies as a result of the work of the Ontology Lexicon community group (OntoLex-Morph). The module is targeted at the representation of linguistic morphology in dictionaries and other linguistic resources, as well as the formalization of rules for word formation and inflection as employed in computational morphology and grammatical appendices as frequently provided as part of bilingual dictionaries.

 This module operates in combination with the lemon core module and extends it with support for two distinct views on linguistic morphology:

(1) OntoLex-Morph enables the enrichment of lexical entries and individual forms with information about the morphological units that they consist of (descriptive morphology). This improves the capability of OntoLex-Lemon to encode, preserve and document the structure of morphologically complex forms or lexical entries. 

(2) OntoLex-Morph allows the formalization of morphological rules that can be used to produce complex lexical entries and inflected forms from their component morphs and their base forms (generative morphology). This extends OntoLex-Lemon resources with a framework that describes how to produce and analyze complex lexical entries or inflected forms.

 OntoLex-Morph has been designed with the premise of making OntoLex-lemon applicable to morphologically rich languages of any type, supporting both fusional and agglutinative morphology, and thereby contributing to a truly multilingual web.

The RDF file with the OntoLex lemon morph module can be found at [http://www.w3.org/ns/lemon/morph](http://www.w3.org/ns/lemon/morph).
</section>

<section id="sotd">

This document is a draft of the OntoLex community group, released for public review. It reflects the consensus reached in the group's regular discussions, but it may still change in response to the comments received.

Comments are welcome, either as [GitHub issues](https://github.com/ontolex/morph/issues) or by email to [public-ontolex@w3.org](mailto:public-ontolex@w3.org) ([subscribe](mailto:public-ontolex-request@w3.org?subject=subscribe), [archives](https://lists.w3.org/Archives/Public/public-ontolex/)).

</section>

<section id="introduction">

## Introduction

Morphology is a vital and, in many languages, very sophisticated part of language, and as such, it has been an important part of the work of lexicographers. In traditional print dictionaries, irregular morphological information is provided in abbreviated terms that can only be deciphered with significant knowledge of the language; however, digital dictionaries are capable of representing this information in a more structured and machine-readable way. The OntoLex-Morph module is designed to provide a way to represent morphological information in a structured way that is compatible with the OntoLex-Lemon model.

The morphology module aims at fulfilling two modelling purposes:

1. Stating elements that are involved in the decomposition of <a data-cite="ontolex#LexicalEntry">lexical entries</a> and <a data-cite="ontolex#Form">forms</a>, both of which are established in the OntoLex-Lemon core model and are extended here.
    - Morphological decomposition on the lexical entry level can be achieved with the ontolex <i>decomp</i> module. Lexical entries can be decomposed into components of different kinds, such as lexical entries, inflectional and derivational affixes, stems, roots. However, a lexical entry cannot be composed of a form.

    - Morphological decomposition on the form level can be achieved with the property '[=consists of=]' in this module. Elements of which a form can consist are roots, stems and all kinds of morphs including inflectional and derivational affixes and zero morphs.

2. Enabling the representation of building patterns that are involved in the formation of <a data-cite="ontolex#LexicalEntry">lexical entries</a> and <a data-cite="ontolex#Form">forms</a>.
    - Representation of decompositional building patterns for lexical entries.
    - Representation of decompositional building patterns for forms.

While the model is not capable of providing fine-grained descriptions of phonological and morphophonological processes, the module is capable of representing the morphological processes that are involved in the formation of lexical entries and forms. The module covers use cases typically found in the representation of dictionary data, such as the representation of inflectional and derivational paradigms, as well as the representation of morphological rules that are used in computational morphology.
In order to model more complex morphological representations, users can employ the MMoOn Core ontology --- [The Multilingual Morpheme Ontology](https://github.com/MMoOn-Project/MMoOn).


The OntoLex-Morph module aims to represent both traditional dictionary content (which contains only abbreviated information about morphological rules and paradigms, often organized in appendices) and structured computational data (morphological dictionaries) as used in language technology, with the goal of making resources from one community more accessible to the other.

![Overall structure of the OntoLex-Morph module](OntoLex Morph.drawio.png)

The diagram above follows UML class diagram conventions: boxes are classes (with datatype properties listed as attributes), arrows with a hollow triangle head denote [subclass](https://www.w3.org/TR/rdf-schema/#ch_subclassof) relations, plain arrows labelled with a property name denote object properties from domain to range, and the diamond on [=consists of=] marks that a form consists of morphs. Grey boxes and grey labels are classes and properties defined outside this module, in the OntoLex core and the Variation and Translation module; all other classes are defined by the Morph module.

OntoLex-Morph is an extension of the OntoLex model designed to represent morphological processes—such as inflection, derivation, and compounding—across languages, supporting both structural and semantic aspects of morphemes, rules, and grammatical constraints. It enables the formalization of morphological data from various sources, facilitates interoperability between computational morphologies, and supports use cases like generating linguistic labels for ontologies or modelling morphology as a knowledge graph. Central to the model are three classes—morph, rule, and grammatical meaning—which interact to describe how base forms are transformed into surface forms while capturing their morphosyntactic and semantic features.

</section>

<section id="namespaces">

## Namespaces

The following namespace prefixes are used throughout this document, including in the Turtle examples:

```turtle
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .
@prefix xsd: <http://www.w3.org/2001/XMLSchema#> .
@prefix ontolex: <http://www.w3.org/ns/lemon/ontolex#> .
@prefix vartrans: <http://www.w3.org/ns/lemon/vartrans#> .
@prefix morph: <http://www.w3.org/ns/lemon/morph#> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .
@prefix lexinfo: <http://www.lexinfo.net/ontology/3.0/lexinfo#> .
@prefix paralex: <https://www.paralex-standard.org/paralex_ontology.xml#> .
@prefix : <http://www.example.com/#> .
```

`morph:` is the namespace defined by this module. `ontolex:` and `vartrans:` are namespaces of the OntoLex-Lemon core model and its variation & translation module, which this module extends. `rdf:`, `rdfs:`, `owl:` and `xsd:` are standard W3C namespaces used throughout. `skos:`, `lexinfo:` and `paralex:` are external vocabularies used in the examples to represent grammatical meanings and concepts.

The empty prefix `:` is used in the examples for illustrative data that is not part of any of the above namespaces. Other namespaces are declared in the example that uses them.

</section>

<section id="morphological-segments">

## Morphological Segments

_Morphs_ are the basic building blocks within the module that map to a single 
unit of meaning or grammatical function. They can be roots, stems and all kinds of morphs including inflectional & derivational affixes and zero morphs.
Morphs represent a single version (allomorph) of a morpheme, which is a more abstract concept. Morphs can be
either bound morphs, which cannot stand alone, or free morphs, which can stand alone as a word. A free morph 
may correspond to a single concept such as "tea" or "pot" in "teapots", while a bound morph may be the plural suffix "-s".

<section id="morphs">

## Morphs

The class [=Morph=] provides a way to represent sub-word elements and attach grammatical information to them.

<div class="entity" about="morph:Morph" typeof="owl:Class">

<class property="rdfs:label" lang="en">Morph</class>

<div property="rdfs:comment" lang="en">A <dfn>Morph</dfn> represents any element of morphological analysis below the word level.</div>

<div class="description">
<subclass>ontolex:LexicalEntry</subclass>
</div>

</div>

<!-- <div class="note">
- can carry `lexinfo:termElement` (for what?)
- can consist of other morphs [MP: not in the last version of the diagram; is that intended?] [MI: true, this is no longer the case, but LexicalForms can be, using decomp, so I think we cannot restrict it]
- the model is agnostic as to whether this represents a morpheme or one of its allomorphs, but as a lexical entry
- meaning: glossing information associated with the morph
- baseConstraint: (for affixes) contraints on the elements that this morph can be applied to
- other types of morph (roots, stems, transfix, etc.) are not defined in the module but should be defined in Lexinfo
</div> -->

The <span about="http://www.w3.org/ns/lemon/ontolex#Affix"><a data-cite="ontolex#Affix">Affix</a> class in the core module is <span property="rdfs:subClassOf" resource="http://www.w3.org/ns/lemon/morph#Morph">a subclass of Morph.</span></span>

The property [=consists of=] relates a form with the morphs from which it is constructed.

<div class="entity" about="morph:consistsOf" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Consists of</objectProperty>

<div property="rdfs:comment">
<dfn>Consists of</dfn> states into which morph resources a form resource can be segmented.
</div>

<div class="description">
<domain>ontolex:Form</domain>
<range>[=Morph=]</range>
<subproperty>rdfs:member</subproperty>
</div>
</div>

<div class="note">
While it might seem counterintuitive that <a data-cite="ontolex#Form">forms</a> can consist of <a data-cite="ontolex#LexicalEntry">lexical entries</a>, this follows from the class hierarchy: <a data-cite="ontolex#Affix">affix</a> is a subclass of [=Morph=], which is in turn a subclass of <a data-cite="ontolex#LexicalEntry">lexical entry</a>. In reality, this means that a form can be decomposed into abstract entities (morphs) with the form's grammatical meaning emerging from the grammatical meaning of its components and its <a data-cite="ontolex#writtenRep">written representation</a> based on their <a data-cite="ontolex#canonicalForm">canonical forms</a>.
</div>

Here is a simple example of a segmentation of the English plural form *cats*:

<aside class="example" src="examples/example_1.ttl" title="Segmentation of the English plural form cats">

```turtle
:cats a ontolex:Form ;
    ontolex:writtenRep "cats"@en ;
    morph:consistsOf :cat,  :s .

:cat a morph:Morph .

:s a ontolex:Affix .
```
</aside>

This representation does not give the order of the morphs within the word, which
is enough for some cases (and even useful when the order may be considered ambiguous, e.g. with infixation).
However, for many applications,  it is necessary to provide this information. To do so, the morphs can
be modelled as an [RDF sequence](https://www.w3.org/TR/rdf-schema/#ch_seq) by means of the [RDF container membership properties](https://www.w3.org/TR/rdf-schema/#ch_containermembershipproperty) `rdf:_1`, `rdf:_2`, etc.

<aside class="example" src="examples/example_2.ttl" title="Ordered segmentation of the English plural form cats">

```turtle
:cats a ontolex:Form ;
    ontolex:writtenRep "cats"@en ;
    morph:consistsOf :cat,  :s ;
    rdf:_1 :cat ;
    rdf:_2 :s .

:cat a morph:Morph .

:s a ontolex:Affix .
```
</aside>

</section>

<section id="grammatical-meanings">

## Grammatical Meanings

The class [=grammatical meaning value=] is used to gloss information associated with the morph, form or rule. This can be either a single element or a node which bundles together several grammatical meanings, e.g. first person and singular. The recommended vocabulary to use for the meanings is [LexInfo](https://lexinfo.net/).

<div class="entity" about="morph:GrammaticalMeaningValue" typeof="owl:Class">

<class property="rdfs:label" lang="en">Grammatical Meaning Value</class>

<div property="rdfs:comment">
<dfn>Grammatical meaning value</dfn> can be used to represent (bundles of) values of different morpho-syntactic or morpho-semantic features expressed by a form, morph or rule (e.g., value 'nominative' for feature 'case', value 'singular' for feature 'number', etc.; or the feature bundle composed by the latter two values, in a fusional language where they are expressed cumulatively, e.g. Latin)
</div>

</div>

<!-- <div class="note">
- should use lexinfo resources or instances with `rdfs:label`
- can represent *either* an individual feature or a feature bundle
</div> -->

The [=grammatical meaning=] relates an instance of the class [=morph=] to an instance of the class [=grammatical meaning value=]. In addition to morphs, the subject of this property can be a <a data-cite="ontolex#Form">form</a> as an aggregate of morphs or a [=rule=] — a rule stating how the form was formed. More details on the rules can be found in the [corresponding section](#morphological-rules).

<div class="entity" about="morph:grammaticalMeaning" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Grammatical Meaning</objectProperty>

<div property="rdfs:comment">
The <dfn>grammatical meaning</dfn> property assigns a grammatical meaning to a morph, form, or rule
</div>

<div class="description">
<domain>ontolex:Form OR [=Morph=] OR [=Rule=]</domain>
<range>[=Grammatical Meaning Value=]</range>
</div>
</div>

For instance, we can update the previous example of the English plural form *cats*, and add the assignment of grammatical meaning to the form and to the corresponding plural morph, which can be expressed in this way.

<aside class="example" src="examples/example_3.ttl" title="Segmentation of the English plural form 'cats'">

```turtle
:cats a ontolex:Form ;
    ontolex:writtenRep "cats"@en ;
    morph:grammaticalMeaning [ lexinfo:number lexinfo:plural ; ] ;
    morph:consistsOf :cat,  :s .

:cat a morph:Morph .

:s a ontolex:Affix ;
    morph:grammaticalMeaning [ lexinfo:number lexinfo:plural ] .
```
</aside>

In this case, we create a blank node for the grammatical meaning that corresponds to a single feature in Lexinfo. We could also define instances for common morphological meanings and reuse these objects.

For example, in the Latin form *lupus*, the nominative case and singular number are expressed cumulatively by the affix *-us*. This is a common combination; therefore, an instance of [=Grammatical Meaning Value=] is introduced for that feature bundle. This time we use Lexinfo vocabulary alongside the [Paralex vocabulary](https://www.paralex-standard.org/) — even though Lexinfo is the preferred way to represent grammatical features in OntoLex, there is no restriction on this.

<aside class="example" src="examples/example_4.ttl" title="Segmentation of the Latin nominative singular form 'lupus'">

```turtle
:lupus a ontolex:Form ;
    ontolex:writtenRep "lupus"@la ;
    morph:grammaticalMeaning :nom.sg ;  
    morph:consistsOf :lup , :us .

:lup a morph:Morph .

:us a ontolex:Affix ;
    morph:grammaticalMeaning :nom.sg .

:nom.sg a morph:GrammaticalMeaningValue ;
    lexinfo:case lexinfo:nominativeCase ;
    lexinfo:number lexinfo:singular ;
    paralex:composedOf lexinfo:nominativeCase , lexinfo:singular . 
```
</aside>

</section>

<section id="base-forms">

## Constraints and Base Forms

Constraints may be specified on a morph to indicate which grammatical features it can be combined with. This is important for the generation of inflected forms, as it allows us to specify which morphs can be used together in a particular context. For example, in the case of the English plural morpheme '-s', it can only be used with nouns. This information can be encoded using the property [=base constraint=], which links a morph to its constraints.

The property [=base constraint=] is used to encode information about morphosyntactic constraints for a certain morph, i.e. which grammatical characteristics it requires.

<div class="entity" about="morph:baseConstraint" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Base Constraint</objectProperty>

<div property="rdfs:comment">
<dfn>Base constraint</dfn> defines the grammatical characteristics of the stem or base that a derivational or inflectional morpheme can be combined with
</div>

<div class="description">

<domain>[=Morph=] OR [=Rule=]</domain>

<range>[=Grammatical Meaning Value=]</range>
</div>
</div>

For example, an element for nominal inflection can only be applied to nouns, and derivational affixes can have similar constraints. Note that such information is not applicable to a <a data-cite="ontolex#Form">form</a> because this describes only the result of the application of a rule or the addition of a particular morph.

As a concrete example, the fact that the English affix -s expresses plural number if attached to nouns, and 3rd person singular agreement if attached to verbs, can be coded as follows using [=base constraint=].

<aside class="example" src="examples/example_5.ttl" title="Base constraints for the English affix -s">

```turtle
:s_pl a ontolex:Affix ;
    morph:grammaticalMeaning lexinfo:plural ;
    morph:baseConstraint [
      lexinfo:partOfSpeech lexinfo:noun  ] .

:s_3sg a ontolex:Affix ;
    morph:grammaticalMeaning :3.sg ;
    morph:baseConstraint [
      lexinfo:partOfSpeech lexinfo:verb ] .
```
</aside>

<!-- Discussion/History:
- CC 2022-10-24: by analogy with morph:grammaticalMeaning, this property should also be applicable to rules to specify necessary preconditions.
 -->

The property [=base form=] is used when some of the derived or inflected forms are formed from a non-canonical form of a lexical entry.
This property is necessary both to represent this information for manual consumption and to be used together with generation rules to provide input data for generating inflected or derived forms.

<div class="entity" about="morph:baseForm" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Base Form</objectProperty>

<div property="rdfs:comment">
<dfn>Base form</dfn> is a subproperty of <a data-cite="ontolex#lexicalForm">lexical form</a> that indicates the form that is taken as base for the application of inflection or derivation rules to generate other forms.
</div>

<div class="description">

<domain>ontolex:Word</domain>

<range>ontolex:Form</range>

<subproperty>ontolex:lexicalForm</subproperty>
</div>
</div>

One example is German verbal inflection (e.g., for *gehen* "to go"), where the canonical form (*gehen*, infinitive) is derived from the base form (*geh-*, stem) by means of a suffix (*-en*, infinitive marker), like other inflected forms (*geh*, *gehst*, *geht* "I/you go; he/she/it goes").

</section>
</section>

<aside class="example" src="examples/example_6.ttl" title="Base form for the German verb 'gehen'">

```turtle
:gehen a ontolex:LexicalEntry ;
    ontolex:canonicalForm :gehen_form ;
    morph:baseForm :geh_form .

:geh_form a ontolex:Form ;
    ontolex:writtenRep "geh"@de .
```
</aside>

<section id="morphological-rules">


## Morphological Rules

Morphology in a dictionary is often given in short forms, which the reader must 
interpret to generate the full forms. In the context of a digital resource, this
process can be automated. The OntoLex-Morph module provides classes and properties that allow the specification of _rules_ that can be used to generate derived lexical entries or inflected forms based on existing lexical entries. The application
of these rules is intended to be equivalent across different implementations of the 
model.

Here are the 4 most common situations regarding when and how the generation happens:

1. The lexicon is completely static; no rules are provided: no generation is necessary.
2. The lexicon has canonical forms and a set of rules that specify how to generate the rest of the forms: the generation can be started offline, adding the generated forms to the graph database.
3. Like in the previous case, the lexicon has canonical forms and a set of rules, but the user does not want to pre-generate the forms: the forms are generated on the fly, during or immediately after the querying step.
4. This can also be a mixture of the two approaches: for most of the entries, there are rules and no pre-generated forms, but for highly irregular forms, ones which require complex morphophonological transformations, the forms are pre-generated: the generation can be started offline or on-the-fly for the entries which have rules.

In order to keep the model from becoming too complex, **one rule** represents an atomic transformation and almost always corresponds to exactly **one morph** (except for e.g. circumfixes that are analysed as two separate morphs). For fusional languages like Latin, it is used to describe the production of exactly **one form** (in the case of inflection) **or** exactly **one lexical entry** (in the case of derivation). <!-- added a clarification about circumfix-like derivation -->
This does not hold for agglutination, where one form is created by applying several rules (i.e. adding several suffixes). More details on this can be found in the section on [inflection slots](#inflection-slots).

<div class="entity" about="morph:Rule" typeof="owl:Class">

<class property="rdfs:label" lang="en">Rule</class>


<div property="rdfs:comment">
A <dfn>rule</dfn> represents the formal operation applied to a base form to obtain another form (inflectionally or derivationally related to it).
It must contain either 'rule example' or 'replacement' (or both). In addition, a human-readable string representation of a morph should be provided as an RDFS label, e.g. “-s”@en for usual PL in English. One rule applies exactly one morphological transformation, i.e. adds one morph.
</div>

</div>

<section id="examples">

## Examples

The property [=rule example=] provides a way to link a rule to an example of a class of forms that share a morphological process. It is necessary in cases where the way the form that is generated is not specified, but we still want to represent a morphological transformation. This is a common case for retrodigitised dictionaries.

<div class="entity" about="morph:ruleExample" typeof="owl:DatatypeProperty">

<dataProperty property="rdfs:label">rule example</dataProperty>

<div property="rdfs:comment">
A <dfn>rule example</dfn> is a single form that demonstrates a class of forms that can be generated by a single rule with no allomorphy.
</div>

<div class="description">

<domain>[=Rule=]</domain>

<range>rdf:langString</range>
</div>
</div>

<aside class="example" src="examples/example_7.ttl" title="A rule showing lenition in Irish">

```turtle
:lenition_rule a morph:Rule ;
    morph:ruleExample "bhean"@ga .
```
</aside>

</section>

<section id="morphological-replacement">

## Replacement

Replacements are used to describe transformations of stems by the replacement of 
zero or more characters by other characters. 

<div class="entity" about="morph:ReplacementFormula" typeof="owl:Class">

<class property="rdfs:label" lang="en">Replacement Formula</class>

<div property="rdfs:comment">
<dfn>Replacement Formula</dfn> is a class that can be used to represent the morphological transformation that is applied to a base form to obtain another form (inflectionally or derivationally related to it). 
</div>

</div>

The [=replacement=] property relates a rule to an object that describes the morphological transformation required to produce a valid form according to the rule.

The Morph module does not limit the exact way to represent these transformations since this can be represented in many ways that have been developed and used in the field of computational morphology and beyond: finite state automata and equivalent to them regular expressions, morphology-specific formalisms like [KIMMO](https://software.sil.org/pc-kimmo/) for two-level morphology. As part of the model, we provide one such way — replacement with regular expressions, which will be used in the examples in the subsequent sections.

<div class="entity" about="morph:replacement" typeof="owl:DatatypeProperty">

<dataProperty property="rdfs:label">replacement</dataProperty>


<div property="rdfs:comment">
The <dfn>replacement</dfn> property states the replacement pattern that is involved in a morphological rule for the generation of a form.
</div>

<div class="description">

<domain>[=Rule=]</domain>
<range>[=Replacement Formula=]</range>
</div>

</div>

The class [=regex replacement=] is used to describe a morphological transformation using a regular expression. The specific syntax to use is the [XPath syntax](https://www.w3.org/TR/xpath-functions/#regex-syntax) for compatibility with SPARQL.


<div class="entity" about="morph:RegexReplacement" typeof="owl:Class">

<class property="rdfs:label" lang="en">Regex Replacement</class>

<div property="rdfs:comment">
<dfn>Regex replacement</dfn> can be used to represent the regular expression-based substitution that produces an inflected or derived surface form.
</div>

<div class="description">
<subclass>[=Replacement Formula=]</subclass>
</div>

</div>

The source and the target for the substitution are expressed with the properties [=source regex=] and [=target regex=] correspondingly.

These properties should not have a language tag since these are patterns with special characters, not natural language strings.
Note, however, that implementations of generators that use these properties should insert a language code when generating properties that require one (e.g. ontolex:writtenRep).

<div class="entity" about="morph:sourceRegex" typeof="owl:DatatypeProperty">

<datatypeProperty property="rdfs:label" lang="en">Source Regex</datatypeProperty>

<div property="rdfs:comment">
A <dfn>source regex</dfn> is a string pattern which is used as a basis for the substitution.
</div>

<div class="description">

<domain>[=Regex Replacement=]</domain>

<range>xsd:string</range>
</div>
</div>


<div class="entity" about="morph:targetRegex" typeof="owl:DatatypeProperty">

<datatypeProperty property="rdfs:label" lang="en">Target Regex</datatypeProperty>

<div property="rdfs:comment">
<dfn>Target regex</dfn> is a string template that denotes a target for the substitution.
</div>

<div class="description">

<domain>[=Regex Replacement=]</domain>

<range>xsd:string</range>
</div>
</div>

<aside class="example" src="examples/example_8.ttl" title="A rule for forming a genitive singular form of Latin word lupus">

```turtle
:gen_sg_rule a morph:Rule ;
    morph:replacement [
        a morph:RegexReplacement ;
        morph:sourceRegex "us$" ;
        morph:targetRegex "i" ;
    ] .
```
</aside>


The target can use variables `$N` to refer to the substrings captured by parenthesised expressions in the source string (e.g. `$1` for the first pair of parenthesis, `$2` for the second, etc.).


<aside class="example" src="examples/example_9.ttl" title="Formation of German perfect forms">

```turtle
:perfect_rule a morph:Rule ;
    morph:replacement [
        a morph:RegexReplacement ;
        morph:sourceRegex "^(.*)en$" ;
        morph:targetRegex "ge$1t" ;
    ] .
```

</aside>

In the above example, the source string `^(.*)en$` captures the stem of the verb, which is then used in the target string `ge$1t` to form the perfect tense of the verb. The `ge` prefix is added to the stem, and the `t` suffix is added to indicate the perfect tense, such as *gemacht* "done" from *machen* "to do".

<!--<div class="note">
TO DISCUSS: RDF 1.1 recommends NFC normalization for all entities.

Unless specified otherwise (in the documentation of a resource), implementations SHOULD provide NFD-normalized Unicode strings for the [=source regex=] and [=target regex=] properties, so that diacritics are separated from the base character as combining characters. This is a best practice that simplifies the writing of rules in many cases, as diacritic and base characters can be manipulated independently from each other.
<div>-->

</section>

<section id="involves">

## Involves

It is a good practice to preserve information about the morph that is used to generate a form or an entry. The property [=involves=] provides a way to do exactly that.
We recommend adding this property to every rule. In cases where [=Morph=] instances are created dynamically during the generation process, this property should be added dynamically during generation.

<div class="entity" about="morph:involves" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Involves</objectProperty>

<div property="rdfs:comment">
The <dfn>involves</dfn> property links a [=Rule=] to the [=Morph=] that is involved in the process.
</div>

<div class="description">

<domain>[=Rule=]</domain>

<range>[=Morph=]</range>
</div>
</div>
 
<aside class="example" src="examples/example_10.ttl" title="Inflection of the German verb 'aufstehen' in the perfect tense">

```turtle
:aufgestanden a ontolex:Form ;
    morph:consistsOf :auf , :ge, :stand , :en .

:perfect_tense_rule a morph:Rule ;
    morph:involves :ge, :en .
```
</aside>

<!-- TO DISCUSS: This doesn't work! MI: morph:involves was used incorrectly hence it didn't work -->

<!-- <div class="note">
Note that this does not encode order. <br/> MI: Each rule corresponds to exactly one Morph, so there is no need for ordering
MI correcting MI: In this case we need two morphs (:auf will be there already, the rule involves only :ge and :en). The ordering will be based on the replacement and adding ordering to morph:consistsOf is on the side of implementations, not on the specs.
</div> -->

</section>

<section id="generates">

## Generates

Both inflection and word formation rules can be used to generate forms: inflection rules generate word forms of a lexical entry other than the canonical and/or base forms, while word formation rules generate the canonical form (or possibly also other forms) of a lexical entry from the base form of another, morphologically related lexical entry.
The form and the rule that was used to generate it can be connected using the property [=generates=].

<div class="entity" about="morph:generates" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Generates</objectProperty>

<div property="rdfs:comment">
The <dfn>generates</dfn> property connects a rule to the form generated from it.
</div>

<div class="description">

<domain>[=Rule=]</domain>

<range>ontolex:Form</range>

</div>
</div>

<aside class="example" src="examples/example_11.ttl" title="Generation of German forms 'aufgestanden' and 'Schönheit'">

```turtle

:perfect_tense_rule a morph:Rule ;
    morph:generates :aufgestanden-form .

:_heit-rule a morph:Rule;
            morph:generates :schoenheit-form.

```
</aside>



</section>

</section>

<section id="inflection">

## Inflection

Inflectional morphology is a part of morphological description concerned with different forms of the same lexemes, their syntagmatic properties, i.e. how they are formed and paradigmatic properties, i.e how they are grouped together according to the sets of their forms.
OntoLex-Morph provides a way to express both:

  - **Inflection rules**, modelled with a subclass of [=Rule=], provide a way to model a transformation that creates an inflected form from a canonical form or [another inflected form](#base-types).
  - **Inflection class** groups together words that share the same paradigm, i.e. have exactly the same set of rules applied to it to produce all possible inflected forms.

### Inflection Rules

Inflection rules are used to represent operations that create an inflected form
from a base form. This is a specific subclass of [=Rule=] for the purpose of 
modelling inflection.


<div class="entity" about="morph:InflectionRule" typeof="owl:Class">

<class property="rdfs:label" lang="en">Inflection Rule</class>

<div property="rdfs:comment">
<dfn>Inflection rule</dfn> represents the formal operation applied to a base form of a <a data-cite="ontolex#LexicalEntry">lexical entry</a> to obtain another inflected form of that lexical entry.
</div>

<!-- **morph:inflectionRule** provides information on how to generate inflected forms and, in the case of a dataset with pre-generated forms, links these forms to InflectionRules that were used to generate them. If inflection slots were used, forms might have several rules attached to them. -->

<div class="description">

<subclass>[=Rule=]</subclass>
</div>
</div>

### Inflection Classes

While classes and properties described in the previous section describe the way forms are built, what they consist of, it is also important to group lexical entries together based on sets of their inflected forms, i.e. their paradigms. An [=inflection class=] is a group of lexemes that share the same pattern of inflectional behaviour. Members of an inflection class realize grammatical features (such as tense, number, case, or person) using the same set of affixes, stem changes, or other morphological processes.
In practice, this means that they share the [=rules=] for generating inflected forms.

<div class="entity" about="morph:InflectionClass" typeof="owl:Class">

<class property="rdfs:label" lang="en">Inflection Class</class>

<div property="rdfs:comment">
<dfn>Inflection Class</dfn> represents the inflection class to which a <a data-cite="ontolex#LexicalEntry">lexical entry</a> belongs/is assigned -- e.g., the declension of a noun, or the conjugation of a verb.
</div>
</div>

While theoretically inflection classes can vary in their level of uniformity (cf. the Latin noun third declension, which has plenty of variation in endings), in OntoLex-Morph, an inflection class should not contain allomorphy, i.e. each noun belonging to the same inflection class should share all the possible endings (or apply the exactly the same set of rules).

In addition, an instance of [=Inflection Class=] may contain metadata information about this class.

The link between lexical entries and the corresponding inflection classes is not defined in OntoLex-Morph, but modelled by reusing a
<a data-cite="ontolex#morphologicalPattern">morphological pattern</a>. Inflection rules are connected to their corresponding inflection classes via the [=inflection=] property.

<div class="entity" about="morph:inflection" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Inflection</objectProperty>

<div property="rdfs:comment">
The <dfn>inflection</dfn> property links an inflection rule to the inflection class it pertains to.
</div>

<div class="description">

<domain>[=Inflection Rule=]</domain>

<range>[=Inflection Class=]</range>
</div>
</div>

<!-- In the case of fusional morphology — languages like Greek, Latin or English — there is usually only one morph attached to a form that carries information about inflection. The situation is different for languages with agglutination, where each inflectional value is represented by its own morph. In order to represent this, the model has another class.

In a fusional language like Latin, there is no need to have different inflection slots: a single inflection rule (specific for the inflection class to which the lexical entry is assigned) allows for the generation of the genitive singular form as follows: -->

The example below illustrates the modelling of an inflection class and a rule for the generation of the genitive singular of *lupus* in Latin.

<aside class="example" src="examples/example_12.ttl" title="Inflection rules for the genitive singular of 'lupus' in Latin">

```turtle
:lupus a ontolex:LexicalEntry ;
    ontolex:canonicalForm :lupus_form ;
    ontolex:morphologicalPattern :secondDeclension .

:gen_sg_rule a morph:InflectionRule ;
    morph:ruleExample "lupi" ;
    morph:replacement [
        morph:sourceRegex "us$" ;
        morph:targetRegex "i" ;
    ] ;
    morph:inflection :secondDeclension ;
    morph:grammaticalMeaning :gen.sg .
```
</aside>

A tool or a service capable of applying these inflectional rules and generating forms according to them will generate the following triples:

<aside class="example" src="examples/example_13.ttl" title="Generation of the genitive singular form 'lupi'">

```turtle
:gen_sg_rule morph:generates :lupi ;
    morph:involves :i .

:i a ontolex:Affix ;
    morph:grammaticalMeaning :gen.sg .

:lupi a ontolex:Form ;
    ontolex:writtenRep "lupi"@la ;
    morph:grammaticalMeaning :gen.sg ;
    morph:consistsOf :lup , :i .
```
</aside>

<div class="note">
  In the two examples above, a [=morph=] (`:i`) was not defined in the original data and was generated by the generation implementation.
  In some resources, the information about morphs and morphemes will be readily available. In these cases, [=Morph=] instances and corresponding [=involve=] properties should be reused and only <a data-cite="ontolex#Form">Form</a> instances and [=generates=] properties should be added dynamically by the generation process.
</div>

<section id="inflection-slots">
## Inflection Slots

[=Inflection slots=] are used when a form cannot be formed in just one step and requires two or more morphs to be added.
The main application is for agglutinative languages, where it is used to represent the different grammatical categories that can be expressed by a single morph. In this case, the inflection rule is used to generate a form that is composed of several morphs, each of which corresponds to a different grammatical category. The [=slot=] property is used to specify the order in which the morphs are applied to the base form.

<div class="entity" about="morph:InflectionSlot" typeof="owl:Class">

<class property="rdfs:label" lang="en">Inflection Slot</class>

<div property="rdfs:comment">
<dfn>Inflection slot</dfn>  represents a single slot that can be filled with a morph of a corresponding grammatical category. Since one rule can introduce only one morph, inflection slots are necessary when we need to represent forms that are generated by several independent morphological processes.
</div>
</div>

<div class="note">
For agglutinative languages like Finno-Ugric, Turkic and many more, each grammatical value that is encoded with a morph — e.g. number and case for Finnish nouns — is associated with a single slot. This way, there should be two separate rules for each "cell" in the paradigm: adding number and case morphs to form an inflected Finnish noun form.
</div>

<div class="entity" about="morph:slot" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Slot</objectProperty>

<div property="rdfs:comment">
The <dfn>slot</dfn> property links an inflection rule to the inflection slot it pertains to.
</div>

<div class="description">

<domain>[=Inflection Rule=]</domain>

<range>[=Inflection Slot=]</range>
</div>
</div>


In order to set the order of morphs, the property [=next=] points from one [=Inflection Slot=] to the next.

<div class="entity" about="morph:next" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Next</objectProperty>

<div property="rdfs:comment">
<dfn>Next</dfn> links two consecutive inflection slots. Rules belonging to the object slot can be applied after the first rule has been applied.
</div>

<div class="description">

<domain>[=Inflection Slot=]</domain>

<range>[=Inflection Slot=]</range>
</div>
</div>

The example below demonstrates using inflection slots for number and case grammatical categories in Turkish.

<aside class="example" src="examples/example_14.ttl" title="Inflection rules for the accusative plural of words that inflect like 'adam' in Turkish">

```turtle
:adam a ontolex:LexicalEntry ;
    ontolex:canonicalForm :adam_form ;
    ontolex:morphologicalPattern :noun1_infl_vowelHarmony1 .

:adam_form a ontolex:Form ;
    ontolex:writtenRep "adam"@tur .

:sg_rule a morph:InflectionRule ;
    morph:ruleExample "adam" ;
    morph:replacement [
        morph:sourceRegex "$" ;
        morph:targetRegex "" ;
    ] ;
    morph:grammaticalMeaning [ lexinfo:number lexinfo:singular ; ] ;
    morph:slot :number_slot .

:pl_rule a morph:InflectionRule ;
    morph:ruleExample "adamlar"@tur ;
    morph:replacement [
        morph:sourceRegex "$" ;
        morph:targetRegex "lar" ;
    ] ;
    morph:inflection :noun1_infl_vowelHarmony1 ;
    morph:grammaticalMeaning [ lexinfo:number lexinfo:plural ; ] ;
    morph:involves :lar ;
    morph:slot :number_slot .

:acc_rule a morph:InflectionRule ;
    morph:ruleExample "adami" ;
    morph:replacement [
        morph:sourceRegex "$" ;
        morph:targetRegex "i" ;
    ] ;
    morph:inflection :noun1_infl_vowelHarmony1 ;
    morph:grammaticalMeaning lexinfo:accusativeCase ;
    morph:involves :i ;
    morph:slot :case_slot .

:number_slot a morph:InflectionSlot ;
    morph:next :case_slot ;
    rdfs:comment "slot for number in Turkish nominal inflection" .

:case_slot a morph:InflectionSlot ;
    rdfs:comment "slot for case in Turkish nominal inflection" .
```
</aside>

In order to generate forms of the entry `:adam`, all the rules associated with the corresponding morphological pattern must first be extracted, namely `:sg_rule`, `:pl_rule`, and `:acc_rule`. Next, we must establish the order of inflection slots mentioned in the rules (by looking for the slot that is not used as an object in a [=next=] property).

Then, for the first inflection slot, the correct form is chosen. If there is a [=base type=] specified in the rule, the corresponding form is chosen. Otherwise, the canonical form is used.
Finally, for each inflection slot, the transformation is applied. For the first slot, the initial form is used; after that, the output of one transformation is used as an input for the next.

With each transformation, all the properties in the grammatical meaning associated with the rule are copied to a newly created grammatical meaning. After all the transformations have been applied, the form is created with the constructed grammatical meaning. The initial form and the morphs are added as objects for the [=consists of=] statements.

It is also possible to create Morph elements during generation in case they are not present in the data.

<div class="note">In case there are no inflection slots in the rules, the generation proceeds without using them.</div>

In the case of the example above, the successive application of the two appropriate rules for accusative and plural formation, in the order established by the use of the [=next=] property, allows for the generation of the accusative plural form as follows:

<aside class="example" src="examples/example_15.ttl" title="Generation of the accusative plural form 'adamlar'">

```turtle
:adamlari a ontolex:Form ;
  ontolex:writtenRep "adamlari"@tr ;
  morph:grammaticalMeaning [ 
    lexinfo:case lexinfo:accusativeCase ;
    lexinfo:number lexinfo:plural ] ;
  morph:consistsOf :adam , :lar , :i .
```
</aside>

</section>

<section id="base-types">

## Base Types

In many cases (e.g., with stem alternations), the inflectional paradigm of a single lexical entry involves different bases, e.g., stems. In these cases, it is useful to be able to coindex a base form, a rule and the forms generated by the rule from the respective base. The property [=base type=] is used for this purpose.

<div class="entity" about="morph:baseType" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Base Type</objectProperty>

<div property="rdfs:comment">
<dfn>Base Type</dfn> is used for coindexing a base form, a rule and the forms generated by the rule from the respective base in cases in which the inflectional paradigm of a single lexical entry involves different bases, e.g., stems. 
</div>

<div class="description">

<domain>ontolex:Form OR [=Inflection Rule=]</domain>
</div>
</div>

The values of a base type are URLs that can be further specified in a local 
ontology and some examples values are provided by [LexInfo](https://github.com/ontolex/lexinfo).

For instance, for Latin verbs, in addition to the citation form, dictionaries also record "principal parts" -- i.e., a set of forms from which the full paradigm of a lexeme can be inferred. For example, the entry for *rumpo* in the Lewis and Short dictionary lists the forms:

- *rumpo*, displaying the present stem *rump-*, from which other forms displaying the present stem can be inferred;
- *rupi*, displaying the perfect stem *rup-*, from which other forms displaying the perfect stem can be inferred;
- *ruptum*, displaying the so-called third stem *rupt-*, from which other forms displaying the third stem can be inferred;

This can be modelled with OntoLex-Morph as follows:

<aside class="example" src="examples/example_16.ttl" title="Base types for the Latin verb 'rumpo'">

```turtle
:rumpo a ontolex:LexicalEntry ;
    ontolex:canonicalForm :rumpo_form ;
    morph:baseForm :rupi_form , :ruptum_form ;
    ontolex:morphologicalPattern :ThirdConjugation .

:rumpo_form a ontolex:Form ;
    ontolex:writtenRep "rumpo"@la ;
    morph:grammaticalMeaning :prs.act.ind.1.sg ;
    morph:baseType lexinfo:presentStem .

:rupi_form a ontolex:Form ;
    ontolex:writtenRep "rupi"@la ;
    morph:grammaticalMeaning :prf.act.ind.1.sg ;
    morph:baseType lexinfo:perfectStem .

:ruptum_form a ontolex:Form ;
    ontolex:writtenRep "ruptum"@la ;
    morph:grammaticalMeaning :sup.acc ;
    morph:baseType lexinfo:thirdStem .

:prs_act_ind_2_sg_rule a morph:InflectionRule ;
    morph:ruleExample "rumpis" ;
    	    morph:replacement [
	    morph:sourceRegex "o$" ;
	    morph:targetRegex "is" ;
	    ] ;
    morph:inflection :thirdConjugation ;
    morph:grammaticalMeaning :prs.act.ind.2.sg ;
    morph:baseType lexinfo:presentStem .

:prf_act_ind_2_sg_rule a morph:InflectionRule ;
    morph:ruleExample "rumpisti" ;
    morph:replacement [
	    morph:sourceRegex "$" ;
	    morph:targetRegex "sti" ;
	    ] ;
    morph:inflection :firstConjugation , :secondConjugation , :thirdConjugation , :fourthConjugation ;
    morph:grammaticalMeaning :prf.act.ind.2.sg ;
    morph:baseType lexinfo:perfectStem .

:fut_act_ptcp_rule a morph:InflectionRule ;
    morph:ruleExample "rupturus" ;
    morph:replacement [
	    morph:sourceRegex "m$" ;
	    morph:targetRegex "rus" ;
	    ] ;
    morph:inflection :firstConjugation , :secondConjugation , :thirdConjugation , :fourthConjugation ;
    morph:grammaticalMeaning :fut.act.ptcp ;
    morph:baseType lexinfo:thirdStem .
```
</aside>

Note that the inflection rules operating on the perfect and third stem are not only connected to the inflection class of *rumpo*, but also other ones, as they are valid across conjugations.
By applying these rules, the following forms can be generated:

<aside class="example" src="examples/example_17.ttl" title="Generation of the Latin verb forms 'rumpis', 'rupisti' and 'rupturus'">

```turtle
:rumpis_form a ontolex:Form ;
    ontolex:writtenRep "rumpis"@la ;
    morph:grammaticalMeaning :prs.act.ind.2.sg ;
    morph:baseType lexinfo:presentStem .

:rupisti_form a ontolex:Form ;
    ontolex:writtenRep "rupisti"@la ;
    morph:grammaticalMeaning :prf.act.ind.2.sg ;
    morph:baseType lexinfo:perfectStem .

:ruptus_form a ontolex:Form ;
    ontolex:writtenRep "rupturus"@la ;
    morph:grammaticalMeaning :fut.act.ptcp ;
    morph:baseType lexinfo:thirdStem .
```
</aside>

For an inflection rule with [=base type=] specified: If the lexical entry to which it is applied features a [=base form=] or (if these are not defined) a <a data-cite="ontolex#canonicalForm">canonical form</a> with identical [=base type=], apply the rule to this form, only. For a (generated) form, [=base type=] can be used to indicate from which form or with which rule it was generated. [=base type=] can also be used to mark stem classes in resources for which no explicit inflection rules are given.

</section>
</section>
</section>

<section id="word-formation">

## Word Formation

<section id="word-formation-rules">

Another important component of morphological structure is word formation. While inflection is concerned with morphologically related forms of the same lexeme(s), word formation is concerned with morphologically related lexemes, focusing on the specific relationships between them on the one hand, and on the processes by which derivatives can be obtained from their bases (or from each other) on the other hand.
Accordingly, at its core, the modelling of word formation in  OntoLex-Morph operates with two main components:

- Word formation **relations** are established between lexical entries that are morphologically related.
- Word formation **rules** are used to describe the formal instructions involved in the processes of formation of derivatives.

In the following (sub)sections, these two components are described in detail and exemplified.

## Word Formation Relations

A piece of information regarding word formation that is often provided for both traditional dictionaries and digital morphological resources is which lexical entries are morphologically related: for instance, dictionaries often record the base of morphologically complex lexical entries, as illustrated below in the entry for the Italian noun *trattamento* 'treatment', derived from the verb *trattare* 'to treat' in the online Treccani dictionary.

**trattaménto** s. m. [der. di *trattare*]

To be able to not only encode this descriptive information but also possibly further specify it by expressing additional details, in OntoLex-Morph, word formation relations are reified in a dedicated class, [=word formation relation=].
Since word formation relations are relations between different lexical entries, this class is defined as a subclass of the class introduced in the *vartrans* module of OntoLex for such relations -- namely, <a data-cite="ontolex#LexicalRelation">lexical relation</a>.
As a consequence, *vartrans* properties are also used to link lexical entries to the relations holding between them: specifically, each word formation relation is linked through <a data-cite="ontolex#source">source</a> to its base(s) and through <a data-cite="ontolex#target">target</a> to the derivative.

<div class="entity" about="morph:WordFormationRelation" typeof="owl:Class">

<class property="rdfs:label" lang="en">Word Formation Relation</class>

<div property="rdfs:comment">
<dfn>Word Formation Relation</dfn> is a subclass of <a data-cite="ontolex#LexicalRelation">lexical relation</a>  that relates two lexical entries that are morphologically related, with the property <a data-cite="ontolex#target">target</a> linking the relation to the resulting lexical entry, and the property <a data-cite="ontolex#source">source</a> linking it to the morphological base (in derivation) or head and other constituents (in compounding).
</div>

<div class="description">

<subclass>vartrans:LexicalRelation</subclass>

</div>
</div>

Accordingly, the morphological derivation of German *Schönheit* 'beauty' can be encoded as follows:

<aside class="example" src="examples/example_18.ttl" title="Derivation of the German noun 'Schönheit'">

```turtle
:schoenheit-entry a ontolex:LexicalEntry;
             ontolex:canonicalForm [ ontolex:writtenRep "Schönheit"@de ].
:schoen-entry a ontolex:LexicalEntry;
             ontolex:canonicalForm [ ontolex:writtenRep "schön"@de ].
:schoen_heit a morph:WordFormationRelation;
             vartrans:source :schoen-entry;
             vartrans:target :schoenheit-entry.
```
</aside>

The same kind of modelling can be applied to compounds -- i.e., lexemes that are morphologically related to two or more bases; e.g. English  *wallpaper*.

It should be noted that there is another OntoLex module that was envisaged to be usable also for compounding, namely the *decomp* module, devised for the decomposition of complex lexical entries (like Multi-Word Expressions) in their parts. However, in the *decomp* module, the relationship between complex lexical entries and their parts is not reified, as there is no dedicated class, differently than what happens in OntoLex-morph for word formation relations.

As a consequence, to allow for a parallel treatment of different word formation processes (derivation and compounding), a subclass of [=Word Formation Relation=] is introduced for compounding -- namely, [=Compound Relation=]. This can be considered as a reification of the property <a data-cite="ontolex#subterm">subterm</a> introduced in the *decomp* module of OntoLex, which can be used to decompose lexical entries into other lexical entries: hence, the existence of a compound relation entails that the source lexical entry is a subterm of the compound.
Since, by definition, compounds have more than one base, there will also be more than one compound relation: one relation with the target compound should be introduced for each of the constituents of the compound.

<div class="entity" about="morph:CompoundRelation" typeof="owl:Class">

<class property="rdfs:label" lang="en">Compound Relation</class>

<div property="rdfs:comment">
<dfn>Compound Relation</dfn> is a [=Word Formation Relation=] that connects a (lexical entry representing a) morphological constituent of a compound with the (lexical entry representing the) compound. 
</div>

<div class="description">

<subclass>[=Word Formation Relation=]</subclass>

</div>

</div>

Furthermore, compounds can have a head -- i.e., a constituent that imposes its morphosyntactic and semantic properties on the whole word. For instance, It. *capo-stazione* 'station master' inherits the fact of being a masculine noun denoting a person from its head *capo* 'chief', rather than from the other constituent *stazione* 'station'. In morph, a subclass of compound relations is introduced to express this information -- namely, [=compound head=].

<div class="entity" about="morph:CompoundHead" typeof="owl:Class">

<class property="rdfs:label" lang="en">Compound Head</class>

<div property="rdfs:comment">
<dfn>Compound Head</dfn> is a [=Word Formation Relation=] that connects the (lexical entry representing the) morphological head of a compound with the (lexical entry representing the) compound.
</div>

<div class="description">

<subclass>[=Compound Relation=]</subclass>

</div>

</div>


</section>

Accordingly, the morphological derivation of Italian *capostazione* 'station master' (from *capo* 'head'  + *stazione* 'station') can be encoded as follows:

<aside class="example" src="examples/example_19.ttl" title="Derivation of the Italian noun 'capostazione'">

```turtle
:capostazione-entry a ontolex:LexicalEntry;
             ontolex:canonicalForm [ ontolex:writtenRep "capostazione"@it ].
:capo-entry a ontolex:LexicalEntry;
             ontolex:canonicalForm [ ontolex:writtenRep "capo"@it ].
:stazione-entry a ontolex:LexicalEntry;
             ontolex:canonicalForm [ ontolex:writtenRep "stazione"@it ].
:capo-capostazione a morph:CompoundHead;
             vartrans:source :capo-entry;
             vartrans:target :capostazione-entry.
:stazione-capostazione a morph:CompoundRelation;
             vartrans:source :stazione-entry;
             vartrans:target :capostazione-entry.
```
</aside>

### Word Formation Rules

In addition to relations between morphologically related lexemes, one can be interested in expressing the formal instructions needed to generate derived lexemes from their bases. To do that, another subclass of [=rule=] is introduced, alongside [=inflection rule=], namely [=word formation rule=].
Like inflection rules, word formation rules can take as input either the canonical form of the input lexical entry or another form that is used as the base form, and they can involve specific morphs.

<div class="entity" about="morph:WordFormationRule" typeof="owl:Class">

<class property="rdfs:label" lang="en">Word Formation Rule</class>

<div property="rdfs:comment">
<dfn>Word Formation Rule</dfn> represents the formal operation applied to a base form of a source lexical entry to obtain the (canonical) form of another, target lexical entry .
</div>

<div class="description">
<subclass>[=Rule=]</subclass>
</div>

</div>

Word formation rules can also be related to the word formation relations existing between the lexical entries involved through the [=word formation=] property.

<div class="entity" about="morph:wordFormation" typeof="owl:ObjectProperty">

<objectProperty property="rdfs:label" lang="en">Word Formation</objectProperty>

<div property="rdfs:comment">
The <dfn>word formation</dfn> property relates a word formation relation to the word formation rule that is applied to the base form of the source lexical entry in order to obtain the (canonical) form of the target lexical entry.
</div>

<div class="description">

<domain>[=Word Formation Relation=]</domain>

<range>[=Word Formation Rule=]</range>

</div>
</div>

Accordingly, if one wanted to express the formal operation involved in the morphological derivation of German *Schönheit* 'beauty', this can be done as follows:

<aside class="example" src="examples/example_20.ttl" title="Formal operation involved in the derivation of the German noun 'Schönheit'">

```turtle

:schoen_heit a morph:WordFormationRelation;
             vartrans:source :schoen-entry;
             vartrans:target :schoenheit-entry;
             morph:wordFormation :_heit-rule.
:_heit-rule a morph:WordFormationRule;
            morph:replacement [
		        morph:sourceRegex "$" ;
		        morph:targetRegex "heit" ;
			    ] ;
            morph:involves :_heit-morph;
            morph:generates :schoenheit-form.
:_heit-morph a morph:Morph;
            ontolex:lexicalForm [ ontolex:writtenRep "-heit"@de ].

```
</aside>

Two sub-classes of [=word formation rule=] are introduced, corresponding to the traditional division of the realm of word formation into derivation and compounding.
In derivation rules, lexemes are obtained from a single base through the addition of one (or possibly more than one, as in the case of parasynthesis) derivational affixes.

<div class="entity" about="morph:DerivationRule" typeof="owl:Class">

<class property="rdfs:label" lang="en">Derivation Rule</class>

<div property="rdfs:comment">
<dfn>Derivation Rule</dfn> refers to rules that take the base form of one lexical entry as input and generate the (canonical) form of another lexical entry as output through the addition of one or more derivational affix(es).
</div>

<div class="description">

<subclass>[=Word Formation Rule=]</subclass>

</div>

</div>

In [=compounding rules=], two different bases are combined to obtain a new lexeme, possibly also involving an interfix or linking element.

<div class="entity" about="morph:CompoundingRule" typeof="owl:Class">

<class property="rdfs:label" lang="en">Compounding Rule</class>

<div property="rdfs:comment">
A <dfn>Compounding Rule</dfn> refers to rules that take the base form of more than one lexical entry as input to generate the (canonical) form of the output lexical entry.
</div>

<div class="description">

<subclass>[=Word Formation Rule=]</subclass>

</div>

</div>

To illustrate the usage of a [=derivation rule=], the reader is referred to the example given above for word formation rules: indeed, the rule used there can be assigned to the more specific class for derivation rules, with every other assertion remaining unchanged, as this class is a subclass of [=word formation rule=].

<aside class="example" src="examples/example_21.ttl" title="Rule for German 'Schönheit' as a derivation rule">

```turtle

:_heit-rule a morph:DerivationRule;
            morph:replacement [
		        morph:sourceRegex "$" ;
		        morph:targetRegex "heit" ;
			    ] ;
            morph:involves :_heit-morph;
            morph:generates :schoenheit-form.

```
</aside>

As for compounding, the modelling differs slightly to accommodate the ternary input for the rules. The example below illustrates the modelling of a rule involving a linking element for Dutch *schaapskop* 'sheep head'.

<aside class="example" src="examples/example_22.ttl" title="Rules for Dutch 'schaapskop'">

```turtle

:schaapskop-entry a ontolex:LexicalEntry ;
             ontolex:canonicalForm [ ontolex:writtenRep "schaapskop"@nl ] .
:schaap-entry a ontolex:LexicalEntry ;
             ontolex:canonicalForm [ ontolex:writtenRep "schaap"@nl ] .
:kop-entry a ontolex:LexicalEntry ;
             ontolex:canonicalForm [ ontolex:writtenRep "kop"@nl ] .
:schaap-schaapskop a morph:WordFormationRelation ;
             vartrans:source :schaap-entry ;
             vartrans:target :schaapskop-entry ;
             morph:wordFormation :NN-rule .
:kop-schaapskop a morph:WordFormationRelation ;
             vartrans:source :kop-entry ;
             vartrans:target :schaapskop-entry ;
             morph:wordFormation :NN-rule .

:NN-rule a morph:CompoundingRule ;
            morph:replacement [
		          morph:targetRegex "$1s$2" ;
			    ] ;
            morph:involves :_s-morph;
            morph:generates :schaapskop-form.
:s-morph a morph:Morph;
            ontolex:lexicalForm [ ontolex:writtenRep "-s"@nl ].

```
</aside>

Note that, like inflection rules, word formation rules can also operate on a form different from the canonical one. In such cases, the property [=base type=] can be used in the same way as it was illustrated above for inflection. For instance, in Latin, deverbal agent and action nouns in _-or_ and _-io_ are formed on a stem allomorph different from the present stem that is displayed in the citation form of verbs - namely, on the so-called "third stem" displayed in the supine and perfect participle. E.g., for the verb meaning 'to write', we have:

- citation form of the verb: _scribo_ (displaying present stem _scrib_-)
- supine: _scriptum_ (displaying third stem _script_-)
- agent and action nouns: _script-or_, _script-io_.

This state of affairs can be modelled as follows, using [=base form=] and [=base type=] to coindex the supine form _scriptum_ and the rules generating the derivatives _scriptor_ and _scriptio_.

<aside class="example" src="examples/example_23.ttl" title="Rules for derivation of Latin 'scriptor' and 'scriptio'">

```turtle

:scribo a ontolex:LexicalEntry ;
	    ontolex:canonicalForm :scribo_form ;
	    morph:baseForm :scriptum_form .
    
:scribo_form a ontolex:Form ;
	    ontolex:writtenRep "scribo"@la ;
	    morph:baseType lexinfo:presentStem .

:scriptum_form a ontolex:Form ;
	    ontolex:writtenRep "scriptum"@la ;
	    morph:baseType lexinfo:thirdStem .  
		
:agent_rule a morph:WordFormationRule ;
		morph:baseType lexinfo:thirdStem ;
	    morph:replacement [
	    morph:sourceRegex "um$" ;
	    morph:targetRegex "or" ;
        ] .
    
:action_rule a morph:WordFormationRule ;
		morph:baseType lexinfo:thirdStem ;
	    morph:replacement [
	    morph:sourceRegex "um$" ;
	    morph:targetRegex "io" ;
	    ] .
```
</aside>

</section>

<section id="references">

## References

### Normative References

- **[OntoLex-Lemon](https://www.w3.org/2016/05/ontolex/)** — Lexicon Model for Ontologies, the core model extended by this module (including its *vartrans* variation & translation module).
- **[RDF 1.1 Concepts and Abstract Syntax](https://www.w3.org/TR/rdf11-concepts/)**
- **[RDF Schema 1.1](https://www.w3.org/TR/rdf-schema/)**
- **[OWL 2 Web Ontology Language](https://www.w3.org/TR/owl2-overview/)**
- **[XML Schema Definition Language (XSD) 1.1](https://www.w3.org/TR/xmlschema11-2/)**

### Informative References

- **[LexInfo](https://lexinfo.net/)** — recommended vocabulary for representing grammatical meanings.
- **[SKOS Simple Knowledge Organization System Reference](https://www.w3.org/TR/skos-reference/)**
- **[Paralex](https://www.paralex-standard.org/)** — a standard for the representation of inflectional paradigms, used alongside LexInfo in some examples.
- **[MMoOn Core – The Multilingual Morpheme Ontology](https://github.com/MMoOn-Project/MMoOn)** — recommended for modelling more complex morphological representations than covered by this module.
- **[KIMMO](https://software.sil.org/pc-kimmo/)** — an example of a two-level morphology formalism, mentioned as an alternative to the regular expression-based replacements used in this document's examples.
- **[XPath and XQuery Functions and Operators](https://www.w3.org/TR/xpath-functions/)** — source of the regular expression syntax used for `morph:source` and `morph:target`, chosen for compatibility with SPARQL.
- **[SPARQL 1.1 Query Language](https://www.w3.org/TR/sparql11-query/)**

</section>
