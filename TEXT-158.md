# Original Issue:

https://issues.apache.org/jira/projects/TEXT/issues/TEXT-158

## Description

Issue TEXT-158 describes the bug in calculation of Jaccard similarity. The case is with two empty strings:

```
double s = new JaccardSimilarity().apply("", ""); //returns 0, but should return 1
double d = new JaccardDistance().apply("", ""); //returns 1, but should return 0
```

**Given** that I'm a user of the apache commons-text library <br />
**And** I want to use the method `apply(CharSequence left, CharSequence right)` in class JaccardSimilarity (or JaccardDistance)<br />
**And** I set empty strings as parameters `left` and `right`<br />
**When** I call method<br />
**Then** The method output is 1.0 (0.0 for JaccardDistance)<br />

### source code files

    org.apache.commons.text.similarity.JaccardSimilarity (commons-text/src/main/java/org/apache/commons/text/similarity/JaccardSimilarity.java)
    org.apache.commons.text.similarity.JaccardDistanceTest (commons-text/src/test/java/org/apache/commons/text/similarity/JaccardDistanceTest.java)
    org.apache.commons.text.similarity.JaccardSimilarityTest (commons-text/src/test/java/org/apache/commons/text/similarity/JaccardSimilarityTest.java)

## UML Diagram


## FIX

Methods `apply` returned wrong value for the case of empty strings. No it's correct


## PULL Request

https://github.com/apache/commons-text/pull/112

## DIFF


