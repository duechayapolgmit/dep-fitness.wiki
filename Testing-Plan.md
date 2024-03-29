# Testing Strategy

Help resource: [https://katalon.com/resources-center/blog/test-strategy](https://katalon.com/resources-center/blog/test-strategy)

---

DepFitness will be doing testing in both the front-end and the back-end of the application, with separate test types running for each environment. These are done automatically via GitHub workflows and associated testing tools in React Native and other related testing tools for other technologies.

Manual testing, if needed, will be documented as well in this testing strategy.

# Objectives and Scope

Testing, as mentioned above, will be performed in all parts of the application. This includes:

- The front-end aspects of the application, including expected results from inputs, authentication, and output from various services inside the application.
- The back-end aspects of the application, including values from the motion detection component, database connection and storage, as well as connections between other services or technology, if applicable.

# Approach

The approach for testing will be done as follows:

- Planning and Design - The tests would first be written and planned before any development of a feature begins, following the **Test-Driven Development (TDD)** principle. This includes the scope and context behind the feature, inputs and expected outcome from the test. User stories will be accompanying the tests when needed.
- Development - Following TDD, development of the feature would be done. After this, the test case will be written within the software testing tools used (i.e. React Native testing library) as well as any other configurations to be done in the workflow files for each environment.
- Execution - After committing to a branch, and pushed to the GitHub repository, test execution would start and execute the test cases and files automatically. If manual testing is needed, this would also be done in this stage.
- Reporting - After test execution, the results and reports of those tests will be shared, including the quantity of defects (bugs), the current quality of the application and any implications or problems faced during the test execution.

# Testing for Each Environment

Each environment will serve different types of tests. With three environments, the levels of testing will vary:

- **Development** - this environment will include detailed testing, including unit testing, integration testing, and regression testing. (All considered as **functional testing**) These three testing types are detailed and would be written to detail in order to correctly check if each feature is working correctly as intended or not.
- **Staging** - this environment will include acceptance testing and usability testing. These will be focused on testing the application if it fits with the requirements laid out before the development of the application or specific features of the application, as well as quality and satisfaction of the application.
    - Load testing and stress testing may also be performed here, to test how the application handle the potential traffic and load on the application.
- **Production** - this environment will include performance testing and security testing. These are to make sure that the application is working as intended both in terms of performance (response times, hardware utilisation) and security (data security, etc.)
    - On-going tests, should be scheduled when load on production is small

# Tools

These are the following tools that would be used for testing each part of the application:

- Jest - JavaScript testing framework. This is widely used framework and would be used to structure tests in React Native (Expo) and do in-depth testing in the application
    - [https://jestjs.io/](https://jestjs.io/)
    - [https://docs.expo.dev/develop/unit-testing/](https://docs.expo.dev/develop/unit-testing/)
- GitHub Actions - tests workflows will be written using GitHub Actions, to execute tests necessary for the application
- + more (for other technologies, i.e. the posture detection feature)

# Hardware / Software

With testing being done “in the cloud”, testing will be dependent on the execution environment provided by GitHub and Firebase.

When manual intervention is needed, testing will be done in Windows as a primary operating system, with Linux as the secondary OS. Testing will also be done via browsers such as Chrome, Edge, as well as on Android mobile devices (or emulators of said OS)

# Reporting

For automatic tests, test results will be reported and reflected in GitHub, specific to each branch, whether the workflow ran successfully or not. Necessary documentations such as errors or real vs expected outcomes will also be documented alongside, where necessary.

For manual testing, this would be done via documentation of the testing process, the outcomes and any problems faced during testing.

If new defects arose from any of the processes, these would have to be documented in Jira, in order to be lined up and fixed in next iterations of the application.