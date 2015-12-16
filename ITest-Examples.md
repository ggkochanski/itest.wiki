## [ITest Examples](../tree/master/itest-engine/src/test/java/org/itest/test)
### [Simple Example](../blob/master/itest-engine/src/test/java/org/itest/test/example1/SimpleExample.java)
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

### [Interface Example](../blob/master/itest-engine/src/test/java/org/itest/test/example2/InterfaceExample.java)

            @ITestFieldClass(MyInterfaceImpl.class)
            private MyInterface<Date> myInterface;
        
            @ITests({
                    @ITest(name = "dynamic interface", init = "T:{myInterface:{myInterfaceAction(*):1000}},A:[0]", verify = "R:'Thu Jan 01 01:00:01 CET 1970'"),
                    @ITest(name = "interface specific impl", init = "T:{myInterface:{class:org.itest.test.example2.MyInterfaceImpl2}},A:[1000]", verify = "R:'Thu Jan 01 00:59:59 CET 1970'"),
                    @ITest(name = "interface default impl", init = "A:[1000]", verify = "R:'Thu Jan 01 01:00:01 CET 1970'") })
            public String testMethod(Date a) {
                return myInterface.myInterfaceAction(a).toString();
            }
 There are three ways of using interfaces:
 * dynamic interface, mock - definition: myInterface:{myInterfaceAction(\*):1000}. _\*_ means any method with given name, but you can specify accurate argument classes. As a value of myInterface field the dynamic proxy will be created, which returns _new java.util.Date(1000l)_. Regardless of _testMethod_ argument (in this example _new Date(0)_) 'Thu Jan 01 01:00:01 CET 1970' String is returned.
 * specified implementation - definition: myInterface:{class:org.itest.test.example2.MyInterfaceImpl2}. When object of definied _class_ is created other fields may be assigned. [MyInterfaceImpl2](../blob/master/itest-engine/src/test/java/org/itest/test/example2/MyInterfaceImpl2.java) inverses the time (_return new Date( -t.getTime());_). For given method argument (1000 milis), 'Thu Jan 01 00:59:59 CET 1970' is returned.
 * default implementation - when **ITest** does not define interface field implementation, _@ITestFieldClass_ definition is used, in our example [MyInterfaceImpl](../blob/master/itest-engine/src/test/java/org/itest/test/example2/MyInterfaceImpl.java). It reduces init test data preparation effort.


**Note: For abstract classes you can not use dynamic proxy.** You have to provide implementation class, by **ITest** _class_ property definition, or by _@ITestFieldClass_ annotation.

### [Reuse Test Data Example](../blob/master/itest-engine/src/test/java/org/itest/test/example4/ReuseTestDataExample.java)
 [ReuseTestDataExample.java](../blob/master/itest-engine/src/test/java/org/itest/test/example3/ReuseTestDataExample.java)

            private String s;

            @ITests({
                    @ITest(name = "t1", init = "T:{s:abcdbcdcdd},A:[a]", verify = "R:1"), //
                    @ITest(initRef = @ITestRef(use = "t1"), init = "A:[b]", verify = "R:2"),
                    @ITest(initRef = @ITestRef(use = "t1"), init = "T:{s:aaa}", verify = "R:3") })
            public int countChar(char c) {
                int res = 0;
                for (int i = 0; i < s.length(); i++) {
                    if ( c == s.charAt(i) ) {
                        res++;
                    }
                }
                return res;
            }
 * Test name is _t1_, it defines _this.s_ property, argument and expected method return value. When verify is not specified test is not executed, but initial data may be used as a reference.
 * Second **ITest** uses _t1_ test definition, but overrides argument definition with _b_ value, expected result is _2_.
 * Third **ITest** uses _t1_ test definition, but overrides _this.s_ property, method execution expected result is _3_.

### [Collection Example](../blob/master/itest-engine/src/test/java/org/itest/test/example4/CollectionsExample.java)

 * Array and Collection is defined by json array: **[]**
 * Map is defined as an array of {key:,value:} objects. Key object definition is proceeded in the same way like any other object.

 * Currently **ITest** uses met implementations of collections - e.g. when defined in default constructor (_clear()_ method is called before inserting elements) - otherwise: ArrayList, HashSet and HashMap is used.

 _TODO:_ Composite collection without index specified - add at the end action #8
### [Data Provider Example](../blob/master/itest-engine/src/test/java/org/itest/test/example5/DataProviderExample.java)

 [MyEntity.itest](../blob/master/itest-engine/src/test/resources/org/itest/test/example5/MyEntity.itest.json)

			empty:{
				id:null
			},
			example1:{
				id:0,
				value:example,
				modifiedBy:test,
				modifiedTime:0
			} 