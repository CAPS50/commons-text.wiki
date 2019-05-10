# Original Issue
[https://issues.apache.org/jira/browse/TEXT-152](https://issues.apache.org/jira/browse/TEXT-152)

# Description
This was a infine loop that was detected while fixing TEXT-111

This infinite loop can be reproduced with this unit test:

```
@Test
public void testWrapAtStartAndEnd() {
    assertThat(WordUtils.wrap("nabcdefabcdefn", 2, "\n", false, "(?=n)")).isEqualTo("\nabcdefabcdef\n");
}
```

# Source code files
* src/changes/changes.xml
* src/main/java/org/apache/commons/text/WordUtils.java 
* src/test/java/org/apache/commons/text/WordUtilsTest.java 

# FIX
the fix was to compensate the offset calculation for when the match is at the end of the string.
Added also tests for the issue.