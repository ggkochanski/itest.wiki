# Java Inline Test Framework


Testing was never so easy..

    private List<Double> list;

    @ITests({
            @ITest(name = "listInit", init = "T:{list:[1,15.27,.7e-2]}"), //
            @ITest(initRef = @ITestRef(use = "listInit"), verify = "T:{list:{2:7e-3}},R:3"),
    public int getListSize() {
        return list.size();


> Understanding the scope of source code change at early stage is a key of effective product quality management.

1. [[Maven Project Configuration]]
2. [[Execute ITest in JUnit]]
3. [[ITest Definition Syntax]]