# Original Issue:

https://issues.apache.org/jira/projects/TEXT/issues/TEXT-158

## Issue Description and Requirements 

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

### Source code files

    org.apache.commons.text.similarity.JaccardSimilarity (commons-text/src/main/java/org/apache/commons/text/similarity/JaccardSimilarity.java)
    org.apache.commons.text.similarity.JaccardDistanceTest (commons-text/src/test/java/org/apache/commons/text/similarity/JaccardDistanceTest.java)
    org.apache.commons.text.similarity.JaccardSimilarityTest (commons-text/src/test/java/org/apache/commons/text/similarity/JaccardSimilarityTest.java)

## Changes to the Source Code Files

Methods `apply` in JaccardSimilarity and JaccardDistance returned wrong value for the case of empty strings. Now it's correct. Unit tests were changed in order to check right method behavior.


## UML Diagram

The Jaccard similarity coefficient (originally given the French name coefficient de communauté by Paul Jaccard), is a statistic used for gauging the similarity and diversity of sample sets, in our case of strings. The Jaccard is defined as the size of the intersection divided by the size of the union of the sample sets:

![Wiki](https://github.com/milaKisialiova/les-image/blob/master/ces/TEXT-158-3.PNG)

For Jaccard similarity:
![Activity Diagram](https://github.com/milaKisialiova/les-image/blob/master/ces/TEXT-158-4.png)

For Jaccard distance calculate (1 / similarity)

## PULL Request

https://github.com/apache/commons-text/pull/112

## DIFF

Bugfix:

![JaccardSimilarity](https://github.com/milaKisialiova/les-image/blob/master/ces/TEXT-158-1.png)

Test:

![JaccardSimilarityTest](https://github.com/milaKisialiova/les-image/blob/master/ces/TEXT-158-2.png)

## Result

However at some moment fix was accepted by team and merged into master, later changes, made to satisfy reviewers comments, were ignored.