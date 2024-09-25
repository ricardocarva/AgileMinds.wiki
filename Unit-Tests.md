
First, install Unit Test Boilerplate Generator Extension from [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=RandomEngy.UnitTestBoilerplateGenerator) to generate boiler plates for the test cases. Using XUnit is probably the way to go along with Moq, but other frameworks can also be used if preferred.

1. To create unit tests, follow the images below.

![image](https://github.com/user-attachments/assets/29a98f5d-1c40-45ea-a5dc-540a3f95ba3a)


2. Enter these settings

![image](https://github.com/user-attachments/assets/cb419abd-9903-471c-901c-f378010137ff)

## If needed add project references:

![image](https://github.com/user-attachments/assets/2b641805-0b50-4b51-97b1-0e24a0a01c9e)

### The steps to add references are here:

![image](https://github.com/user-attachments/assets/c6e96aa0-0e79-4fa8-bfac-83fb43197600)

![image](https://github.com/user-attachments/assets/38f806da-7e73-4eda-bebc-9f1d68969aa9)





### Good sources to use to explore this topic:

1. https://medium.com/@codebob75/unit-testing-in-c-with-xunit-complete-guide-18ee2b919b05
2. https://medium.com/@jaydeepvpatil225/implementation-of-unit-test-using-xunit-and-moq-in-net-core-6-web-api-539205f1d38f
3. https://learn.microsoft.com/en-us/ef/core/testing/testing-without-the-database
4. https://medium.com/multinetinventiv/dotnet6-integration-testing-with-sqlite-database-883d474f8257
5. https://victormagalhaes-dev.medium.com/test-coverage-analysis-with-coverlet-in-net-2e38df3c6ed7

The (1) is great to get your foot on the door and learn the basics with some examples.

The (2) is good as it shows how to write unit tests for controllers. I personally haven't had much success writing for controllers , and I think we should explore this.

(3) I have used the case here from this link where I used SQLite in-memory to mock the DB. The solution I implemented in that test case is new to me. We dont have this in my test case, but we may use this strategy if needed. The (4) may be useful in that case.

The (5) is something that I'd like to add to our project to generate reports based on code coverage. We should have some kind of requirement to have at least a certain % of our code covered by test cases.