# We are using JUnit as our unit testing tool.
### How to use JUnit testing tool:

* Step 1: Download JUnit Archive
Download a JUnit jar based on the operating system you have on your system.

* Step 2: Set Eclipse Environment
Open eclipse → right click on project and click on property > Build Path > Configure Build Path and add the junit-4.10.jar in the libraries using the button Add External Jar. We assume that your Eclipse has inbuilt JUnit plugin. If it is not available in C:\>eclipse\plugins directory, then you can download it from JUnit Plugin. Unzip the downloaded zip file in the plugin folder of the Eclipse. Finally restart Eclipse.

* Step 3: Verify JUnit installation in Eclipse
Create a project for example, TestJunit in Eclipse at any location. Then create a class MessageUtil to test in the project. Create a test class TestJunit in the project. Finally, right click the program and run as JUnit to verify the output of the program. Verify the result.

   
### Advantages:

1. Enables writing test cases while developing the software that helps test early and detect issues.

2. Ensure the functionality is performing as expected every time the code is modified by the use of repeatable automated test cases.

3. Supported by all IDE including Eclipse, Netbeans, RAD etc.

4. Integrates with Ant and Maven(CI) that enables execuition of test suites or test cases as part of the build process, capturing test result and reporting.

5. Accurate and efficient testing process

### Disadvantages:

1. It cannot do dependency testing as opposed to TestNG framework.

2. It's not suitable for higher level testing i.e. for large test suites.

3. Group testing cannot be done in JUnit.

4. Can't create HTML reports of test cases.

### Programming Code:

package com.javatpoint.logic;

public class Calculation {

//method that returns maximum number

public static int findMax(int arr[]){

int max=0;

for(int i=1;i<arr.length;i++){

if(max<arr[i])

max=arr[i];

}

return max;

}

//method that returns cube of the given number

public static int cube(int n){

return nnn;

}

//method that returns reverse words

public static String reverseWord(String str){

StringBuilder result=new StringBuilder(); 
 
StringTokenizer tokenizer=new StringTokenizer(str," ");  

while(tokenizer.hasMoreTokens()){
  
StringBuilder sb=new StringBuilder(); 
 
sb.append(tokenizer.nextToken()); 
 
sb.reverse();  

result.append(sb);
  
result.append(" "); 
 
}  

return result.toString();  

}  

}

### Testing code:

package com.javatpoint.testcase;

import static org.junit.Assert.assertEquals;

import org.junit.After;

import org.junit.AfterClass;

import org.junit.Before;

import org.junit.BeforeClass;

import org.junit.Test;

import com.javatpoint.logic.Calculation;

public class TestCase2 {

@BeforeClass
  
public static void setUpBeforeClass() throws Exception {  

System.out.println("before class");  

}  

@Before  

public void setUp() throws Exception {  

System.out.println("before");  

}  

@Test  

public void testFindMax(){  

System.out.println("test case find max"); 
 
assertEquals(4,Calculation.findMax(new int[]{1,3,4,2}));  

assertEquals(-2,Calculation.findMax(new int[]{-12,-3,-4,-2}));  

}  

@Test  

public void testCube(){  

System.out.println("test case cube");  

assertEquals(27,Calculation.cube(3)); 
 
}  

@Test  

public void testReverseWord(){  

System.out.println("test case reverse word"); 
 
assertEquals("ym eman si nahk",Calculation.reverseWord("my name is khan"); 
 
}  

@After 
 
public void tearDown() throws Exception {  

System.out.println("after"); 
 
}  

@AfterClass  

public static void tearDownAfterClass() throws Exception { 
 
System.out.println("after class");  

}  

}

### Output:

before class

before

test case find max

after

before

test case cube

after

before

test case reverse word

after

after class\
