## [ITest Examples](../tree/master/itest-engine/src/test/java/org/itest/test)
### [SimpleExample.java](../blob/master/itest-engine/src/test/java/org/itest/test/example1/SimpleExample.java)
* Basic construction:

        @ITests(@ITest(init = "A:[3,16]", verify = "R:19"))
        public int sum(int a, int b) {
            return a + b;
        }
 Single ITest definition, proceeding:
 * Assign value 3 to parameter variable _a_, 
 * assign value 16 to variable _b_, 
 * execute method with assigned parameters, 
 * verify the method result equals 16.
* Simple Generic Example:

        static class Entity<X> {
    
            private final List<X> x;
    
            public Entity(int a, List<X> x) {
                this.x = x;
            }
        }
    
        @ITests({ @ITest(name = "max1", init = "A:[{x:[1,22,333]}]", verify = "R:3"), //
                @ITest(name = "max2", init = "A:[{x:[1,22,333,4444]}]", verify = "R:4") })
        public static int max(Entity<String> e) {
            int res = 0;
            for (String s : e.x) {
                res = Math.max(res, s.length());
            }
            return res;
        }
 max1 ITest proceeding:
 * assign method's first argument: {x:[1,22,333]},
 * proceed: _{_ - creates Entity<String> - notice that Entity class has not default constructor. Generally it is not a problem for [ITestObjectGenerator](../blob/master/itest-iface/src/main/java/org/itest/generator/ITestObjectGenerator.java) implementation. 
**Note: It is not possible to define attributes to constructor.** ITest defines object's fields only.
For recursive or argument validating constructors you can extend [ITestDeclarativeObjectGenerator#newInstance() method](../blob/master/itest-engine/src/main/java/org/itest/impl/ITestRandomObjectGeneratorImpl.java#L145) and insert your implementation to [ITestConfigImpl#setITestObjectGenerator()](../blob/master/itest-engine/src/main/java/org/itest/config/ITestConfigImpl.java#L73) 

 * assign [1,22,33] to _e.x_ field, type of this variable is List<String>, when List is not initialized _new ArrayList()_ is used.
 * use 1 defintion as String, use 22 definition as String, use 333 definition as String and inserts them to _ArrayList_
 * executes method and verify the method results equals 3.