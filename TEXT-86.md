## **Issue Description and Requirements**

TEXT-86 is an issue requesting a feature for the StrBuilder Class. This class builds a String from constituent parts, providing a more flexible API than Java’s native StringBuffer class, with its differences consisting mostly of additional String appending methods, replacing methods and with its subclasses directly having access to the character array. 

Objects of this type contain methods to replace a String for a String and a char for a char. However, and as pointed out by Jira user David Mollitor, there was no method to replace a char for a String object in the StrBuilder buffer attribute. This method would be useful for escaping individual characters. For example: StrBuilder strb = new StrBuilder ("'a'"); strb.replaceAll("'","//'");

**Given** that I'm a user of the apache commons-text library 

**And** I want to use the method replaceAll(char, String) for my StrBuilder object

**And** my original string is "test"

**And** I want to change the 't' char for the "th" String

**When** I call method strb.replaceAll('t',"th")

**Then** I see that the resulting String is "thesth"


## **Changes to the Source Code Files**

The fix had changing effects on the classes StrBuilder.java and the consequent unit test class StrBuilderTest.java.
The fix could be done with a single method, however, given its complexity, it was decided for it to be partitioned into a main method, plus four auxiliary ones.
At the final stage (after refactorings), the method had the following structure:


## **Final Diff**
![Main method (without auxiliary)](https://i.imgur.com/iQ8H9nX.png)




Auxiliary methods:

**countCharOccurrence**: This method scans the (unchanged) buffer and counts the number of times the desired char (search parameter) appears in the String of the buffer. The char occurrence will be an int, which will be used to calculate the new, longer buffer.

![](https://i.imgur.com/x9QuXEE.jpg)



**shiftBufferForString**: Given the auxiliary buffer and the length of the String to switch the char, the method shifts the buffer in the length of the string, creating string.length -1 spaces for the insertion of the string, keeping the remaining characters in buffer unchanged

![](https://i.imgur.com/cpsR31A.jpg)


**replaceCharForString**: Now that the buffer has the necessary spaces to replace the char by the String, this final method does that final replacing, giving the buffer its final shape. 

![](https://i.imgur.com/QLSE9Ve.jpg)


**trimBuffer**: The buffer object in the StrBuilder Class has a fixed size, with several empty positions, which for the sake of allocating space between the char array for a String introduction have to be removed (This presents no side effects to the normal behavior of the class’ operations)
![](https://i.imgur.com/FmCUydw.jpg)


## **UML**
StrBuilder class offers many replace methods. The following use case diagram shows in blue the replace methods previously available in the StrBuilder class, and the new method added in yellow.


![](https://i.imgur.com/uMJt4YC.png) 

## **Merge Request**
As of now, the merge request for this issue is still pending in the Apache page, with discussions on whether it is useful or not to augment deprecated classes. This raises the question: If deprecated (but still used) classes are not supposed to be augmented, why accept Jira issue submissions for them?
