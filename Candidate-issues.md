# Candidate issues

## TEXT-111
* https://issues.apache.org/jira/projects/TEXT/issues/TEXT-111
<br>
<br>

## TEXT-86
* https://issues.apache.org/jira/projects/TEXT/issues/TEXT-86
<br>
<br>


## TEXT-152
https://issues.apache.org/jira/browse/TEXT-152


## TEXT-158
* https://issues.apache.org/jira/projects/TEXT/issues/TEXT-158

### Description

Issue TEXT-158 describe bug in calculation of Jaccard similarity. The case is with two empty strings:

`double s = new JaccardSimilarity().apply("", ""); //returns 0, but should return 1`

`double d = new JaccardDistance().apply("", ""); //returns 1, but should return 0`

**Given** that I'm a user of the apache commons-text library <br />
**And** I want to use the method `apply(CharSequence left, CharSequence right)` in class JaccardSimilarity<br />
**And** I set empty strings as parameters `left` and `right`<br />
**When** I call method<br />
**Then** The method output is 1.0<br />

**Given** that I'm a user of the apache commons-text library <br />
**And** I want to use the method `apply(CharSequence left, CharSequence right)` in class JaccardDistance<br />
**And** I set empty strings as parameters `left` and `right`<br />
**When** I call method<br />
**Then** The method output is 0.0<br />

### source code files

the files involved are:
* org.apache.commons.text.similarity.JaccardSimilarity (commons-text/src/main/java/org/apache/commons/text/similarity/JaccardSimilarity.java)
* org.apache.commons.text.similarity.JaccardDistanceTest (commons-text/src/test/java/org/apache/commons/text/similarity/JaccardDistanceTest.java)
* org.apache.commons.text.similarity.JaccardSimilarityTest (commons-text/src/test/java/org/apache/commons/text/similarity/JaccardSimilarityTest.java)

### fix 
Methods `apply` returned wrong value for the case of empty strings. No it's correct

[Pull Request](https://github.com/apache/commons-text/pull/112)

