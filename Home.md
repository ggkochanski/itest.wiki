# Java Inline Test Framework

Java Inline Test Framework is designed to unit testing by data (without additional source code).
Oriented on re-usage of test data definitions. Applicable for shallow (dynamic proxies) or deep (selected implementations) tests.
You define tests by composing initial data and expected result data.

Testing was never so easy..

    private long[] array;

    private List<Double> list;

    private Map<String, String> map;

    @ITests({
            @ITest(name = "listInit", init = "T:{list:[1,15.27,.7e-2]}"), //
            @ITest(name = "verifyElementValueV1", initRef = @ITestRef(use = "listInit"), verify = "T:{list:{2:7e-3}}"),
            @ITest(name = "verifyElementValueV2", initRef = @ITestRef(use = "listInit"), verify = "T:{list:[{},{},7e-3]}") })
    public int getListSize() {
        return list.size();


    @ITests({ @ITest(name = "allInit", initRef = { @ITestRef(use = "arrayInit"), @ITestRef(use = "listInit"), @ITestRef(use = "mapInit") }),
            @ITest(initRef = @ITestRef(use = "allInit"), verify = "R:8"), //
            @ITest(initRef = @ITestRef(use = "allInit"), init = "T:{array:{3:{},4:{}}}", verify = "R:10") })
    public int getAllSize() {
        return array.length + list.size() + map.size();
    }

> Understanding the scope of source code change at early stage is a key of effective product quality management.

1. [[Maven Project Configuration]]
2. [[Execute ITest in JUnit]]
3. [[ITest Definition Syntax]]