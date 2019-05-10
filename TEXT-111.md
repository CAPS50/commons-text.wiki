# Original Issue:

https://issues.apache.org/jira/projects/TEXT/issues/TEXT-111

## Description

TEXT-111 is an issue about a bug when using the WordUtils.wrap with a regex pattern that would create a matched text with 0 length, that can easily happen when using lookaheads or lookbehinds. The problem was that in that case the substitution was not being properly made. The person that did create the issue did provide the basis for a unit test: 

```
assertThat(WordUtils.wrap("abcdef", 2, "\n", false, "(?=d)")).isEqualTo("abc\ndef");

// produces "abc\nef" instead
```

**Given** that I'm a user of the apache commons-text library <br />
**And** I want to use the method WordUtils.wrap with the regex that has a lookahead (like (?=d) for example) <br />
**And** my original string is "abcdef"<br />
**And** the wrapLength of 2<br />
**And** the wrapLongWords is ste to false<br />
**When** I execute that code and print the result<br />
**Then** I see that the resulting String is "abc\ndef"<br />

### source code files

    org.apache.commons.text.WordUtils (commons-text/src/main/java/org/apache/commons/text/WordUtils.java)
    org.apache.commons.text.WordUtilsTest (/Users/c/Documents/code/github/commons-text/src/test/java/org/apache/commons/text/WordUtilsTest.java)

## UML Diagram

![TEXT-111-Diagram](https://raw.githubusercontent.com/CAPS50/MESW-CES-docs-images/master/TEXT-111-diagram.png?token=AK2N2TS5QDFXSXFCXI6P5I2434EGS)

## FIX

The code was failing when the regex match object was of length of 0, so we keep track of the regex match object and correct the offset at the end if the match is of length 0.

## PULL Request

https://github.com/apache/commons-text/pull/104

## DIFF
```
Index: src/main/java/org/apache/commons/text/WordUtils.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>ISO-8859-1
===================================================================
--- src/main/java/org/apache/commons/text/WordUtils.java	(revision 33ae30ba6ed160f05cd2989a232b8de6558643f0)
+++ src/main/java/org/apache/commons/text/WordUtils.java	(revision ffab903dd3ce06fc22686e989f8e6b68ac06b9bf)
@@ -16,15 +16,15 @@
  */
 package org.apache.commons.text;
 
+import org.apache.commons.lang3.ArrayUtils;
+import org.apache.commons.lang3.StringUtils;
+import org.apache.commons.lang3.Validate;
+
 import java.util.HashSet;
 import java.util.Set;
 import java.util.regex.Matcher;
 import java.util.regex.Pattern;
 
-import org.apache.commons.lang3.ArrayUtils;
-import org.apache.commons.lang3.StringUtils;
-import org.apache.commons.lang3.Validate;
-
 /**
  * <p>
  * Operations on Strings that contain words.
@@ -301,6 +301,7 @@
         final int inputLineLength = str.length();
         int offset = 0;
         final StringBuilder wrappedLine = new StringBuilder(inputLineLength + 32);
+        int matcherSize = -1;
 
         while (offset < inputLineLength) {
             int spaceToWrapAt = -1;
@@ -308,6 +309,7 @@
                     Math.min((int) Math.min(Integer.MAX_VALUE, offset + wrapLength + 1L), inputLineLength)));
             if (matcher.find()) {
                 if (matcher.start() == 0) {
+                    matcherSize = matcher.end() - matcher.start();
                     offset += matcher.end();
                     continue;
                 }
@@ -336,10 +338,12 @@
                     wrappedLine.append(str, offset, wrapLength + offset);
                     wrappedLine.append(newLineStr);
                     offset += wrapLength;
+                    matcherSize = -1;
                 } else {
                     // do not wrap really long word, just extend beyond limit
                     matcher = patternToWrapOn.matcher(str.substring(offset + wrapLength));
                     if (matcher.find()) {
+                        matcherSize = matcher.end() - matcher.start();
                         spaceToWrapAt = matcher.start() + offset + wrapLength;
                     }
 
@@ -350,10 +354,15 @@
                     } else {
                         wrappedLine.append(str, offset, str.length());
                         offset = inputLineLength;
+                        matcherSize = -1;
                     }
                 }
             }
         }
+
+        if (matcherSize == 0) {
+            offset--;
+        }
 
         // Whatever is left in line is short enough to just pass through
         wrappedLine.append(str, offset, str.length());
Index: src/test/java/org/apache/commons/text/WordUtilsTest.java
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>ISO-8859-1
===================================================================
--- src/test/java/org/apache/commons/text/WordUtilsTest.java	(revision ffab903dd3ce06fc22686e989f8e6b68ac06b9bf)
+++ src/test/java/org/apache/commons/text/WordUtilsTest.java	(revision bba10519cb1bad6a5364ea951d794a7aa7639699)
@@ -16,15 +16,15 @@
  */
 package org.apache.commons.text;
 
+import org.apache.commons.lang3.StringUtils;
+import org.junit.jupiter.api.Test;
+
+import java.lang.reflect.Constructor;
+import java.lang.reflect.Modifier;
+
 import static org.assertj.core.api.Assertions.assertThat;
 import static org.assertj.core.api.Assertions.assertThatIllegalArgumentException;
 
-import java.lang.reflect.Constructor;
-import java.lang.reflect.Modifier;
-
-import org.apache.commons.lang3.StringUtils;
-import org.junit.jupiter.api.Test;
-
 /**
  * Unit tests for {@link WordUtils} class.
  */
@@ -539,4 +539,10 @@
         assertThat(WordUtils.containsAllWords("M", null)).isFalse();
     }
 
+    @Test
+    public void testWrapWithRegexMatchOfLength0() {
+        assertThat(WordUtils.wrap("abcdef", 2, "\n", false, "(?=d)")).isEqualTo("abc\ndef");
+    }
+
+
 }
Index: src/changes/changes.xml
IDEA additional info:
Subsystem: com.intellij.openapi.diff.impl.patch.CharsetEP
<+>UTF-8
===================================================================
--- src/changes/changes.xml	(revision 7486f9aa302ca2eaceec5560dfe66272a82f6952)
+++ src/changes/changes.xml	(revision 7999baacfa543720ac79d924b8ed077894158700)
@@ -46,6 +46,7 @@
   <body>
 
   <release version="1.7" date="2018-MM-DD" description="Release 1.7">
+    <action issue="TEXT-111" type="fix" dev="kinow" due-to="@CAPS50">WordUtils.wrap must calculate offset increment from wrapOn pattern length</action>
     <action issue="TEXT-104" type="update" dev="kinow" due-to="Sascha Szott">Jaro Winkler Distance refers to similarity</action>
     <action issue="TEXT-148" type="add" dev="ggregory">Add an enum to the lookup package that lists all StringLookups</action>
     <action issue="TEXT-127" type="add" dev="ggregory" due-to="Jean-Baptiste REICH, Sebb, Don Jeba, Gary Gregory">Add a toggle to throw an exception when a variable is unknown in StringSubstitutor</action>

```