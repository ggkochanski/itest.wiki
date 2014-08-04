## [ITest Examples](../tree/master/itest-engine/src/test/java/org/itest/test)
### [SimpleExample.java](../blob/master/itest-engine/src/test/java/org/itest/test/example1/SimpleExample.java)

    @ITests(@ITest(init = "A:[3,16]", verify = "R:19"))
    public int sum(int a, int b) {
        return a + b;
    }

Single ITest definition:
Assign 3 to parameter variable _a_, assign 16 to variable _b_, execute method, verify the result equals 16.

