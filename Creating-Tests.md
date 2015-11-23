## Test Template (test_template.pl)

In order to facilitate and speed up the test development process we not only implemented a page object design pattern in our test libraries but also designed a test template that can be utilized as the starting point for _ANY_ test.

The template is saved in GitHub. 

By using this or a similar template we ensure that all test environment variables, test data, and artifacts are initialized correctly every time. This does create some boiler plate code that is repeated in all tests, but the benefits far outweigh the cons (mainly time saved).

Found [here](http://testingbyexample.com/post/99585531384/web-application-automated-test-template-in-perl), is an older example; but logic explained in the details still applies.