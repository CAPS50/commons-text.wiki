# Candidate issues

## TEXT-111
* https://issues.apache.org/jira/projects/TEXT/issues/TEXT-111

### Description

TEXT-111 is an issue about a bug when using the WordUtils.wrap with a regex pattern that would create a matched text with 0 length, that can easily happen when using lookaheads or lookbehinds. The problem was that in that case the substitution was not being properly made. The person that did create the issue did provide the basis for a unit test.

**Given** that I'm a user of the apache commons-text library <br />
**And** I want to use the method WordUtils.wrap with the regex that has a lookahead (like (?=d) for example) <br />
**And** my original string is "abcdef"<br />
**And** the wrapLength of 2<br />
**And** the wrapLongWords is ste to false<br />
**When** I execute that code and print the result<br />
**Then** I see that the resulting String is "abc\ndef"<br />

### source code files

the files involved are:
* org.apache.commons.text.WordUtils (commons-text/src/main/java/org/apache/commons/text/WordUtils.java)
* org.apache.commons.text.WordUtilsTest (/Users/c/Documents/code/github/commons-text/src/test/java/org/apache/commons/text/WordUtilsTest.java)

### UML diagram
TODO

### fix 
The code was failing when the regex match object was of length of 0, so we keep track of the regex match object and correct the offset at the end if the match is of length 0.

### PULL Request
https://github.com/apache/commons-text/pull/104




## TEXT-86
* https://issues.apache.org/jira/projects/TEXT/issues/TEXT-86

### Description

TEXT-86 is an issue requesting a feature for the StrBuilder Class. Objects of this type contain methods to replace a String for a String and a char for a char. However, and as pointed out by Jira user David Mollitor, there was no method to replace a char for a String object in the StrBuilder buffer attribute. This method would be useful for escaping individual characters.
For example: 
`StrBuilder strb = new StrBuilder ("'a'");`
`strb.replaceAll("'","//'");`


**Given** that I'm a user of the apache commons-text library <br />
**And** I want to use the method replaceAll(char, String) for my StrBuilder object<br />
**And** my original string is "test"<br />
**And** I want to change the 't' char for the "th" String<br />
**When** I call method strb.replaceAll('t',"th")<br />
**Then** I see that the resulting String is "thesth"<br />

### source code files

the files involved are:
* org.apache.commons.text.StrBuilder (commons-text/src/main/java/org/apache/commons/text/StrBuilder.java)
* org.apache.commons.text.StrBuilderTest(/Users/c/Documents/code/github/commons-text/src/test/java/org/apache/commons/text/StrBuilderTest.java)

### UML diagram
TODO

### fix 
The method was successfully implemented and tested according to the guildelines established in the project's main page (https://github.com/apache/commons-text), passing its static analysis.

### PULL Request
https://github.com/apache/commons-text/pull/106

## TEXT-152
https://issues.apache.org/jira/browse/TEXT-152