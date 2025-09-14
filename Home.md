# History of how I ported https://github.com/Oaxoa/fp-filters to various csharp


- **Step 01**: Describes the initial steps of porting fp-filters to C#, including project setup, translation strategy, and iterative progress updates.
- **Step 02**: Details the conversion of tests to BDD style using LightBDD, with examples and discussion about adapting test logic for C#.
- **Step 03**: Covers efforts to generate test reports in HTML/Markdown/XML formats using LightBDD, including configuration challenges and solutions.
- **Step 04**: Explains the process of consolidating using directives into global.cs files for both code and test projects, improving project structure and compilation.
- **Step 05**: Focuses on automating code coverage reporting using Coverlet and ReportGenerator, including scripting and integration into the workflow.
- **Step 06**: Chronicles the journey to achieve 100% code coverage, with strategies for incremental improvements, test targeting, and handling edge cases.
- **Step 07**: Discusses adding LINQ-friendly overloads and BDD tests for filter functions, ensuring compatibility and comprehensive test coverage.
- **Step 08**: Documents the addition of StringComparison overloads to string filter functions and corresponding BDD tests, with feedback from code review tools.
- **Step 09**: Details the addition of XML documentation comments to all functions (excluding tests) and explores options for generating API documentation sites.
- **Csharp10**: Describes namespace refactoring to avoid redundancy, troubleshooting compilation issues, and resolving missing method errors.
- **Csharp11**: Outlines steps for deploying the project to NuGet, including automation via GitHub Actions and requirements for secure publishing.
