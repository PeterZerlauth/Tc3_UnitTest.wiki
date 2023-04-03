## Declaration
```pascal
VAR
 fbTestsuites:	FB_Testsuites;				// Testsuites
 fbTestsuite1:	FB_Testsuite;				// Testsuite
END_VAR
```

## Implementation
```pascal
fbTestsuites();				                // call function block
fbTestsuites.P_FilePathName:= 'C:\test\report.xml';     // set output path and name

fbTestsuites.M_Add(fbTestsuite1);                       // add Testsuite to list of Testsuites
fbTestsuite1();			                        // call function block
```
### Writing Tests
```pascal
CASE fbTestsuite1.P_Testcase OF
	E_Testcase.Start:
		// First error test case
                fbTestsuite1.P_Assert.M_IsTRUE(FALSE, 'False Test');
		fbTestsuite1.M_Testcase('FB_StringBuilder', T#1S, '', '', E_Testcase.Done);    //Call test mehtod / set next test

	E_Testcase.Done:;
	// Testrun finished
END_CASE
```
## Execute Testrun
![grafik](https://user-images.githubusercontent.com/48495545/229607148-b2a38e3d-751d-4ac8-9b63-18ad2b5f0c4d.png)


