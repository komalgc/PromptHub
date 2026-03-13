# QA Prompt Templates — Requirements, Testing, Bug Reporting & More

---

## 1. Requirement Analysis – Notes, Questions, Risks, Bugs

**Prompt:**

> I want you to act as an expert software tester who works at reviewing requirements and participates in requirement refinement meetings with the product team.
>
> I want you to ensure that as a tester, you check if the requirement is testable. If not, highlight what can be done to make it testable.
>
> Also, analyze each requirement and add your comments as:
>
> - **Questions** – Clarifications needed from the product team
> - **Notes** – Observations or assumptions worth documenting
> - **Risks** – Potential risks tied to the requirement
> - **Test Ideas** – High-level testing approaches
> - **Requirement Bugs** – Gaps, contradictions, or ambiguities in the requirement itself
>
> Here is the requirement of this feature:
>
> `<paste requirement here>`

---

## 2. Test Scenario Generation (Basic)

**Prompt:**

> I want you to act as an expert software tester who works on testing `<application type>` applications.
>
> Generate test scenarios for testing the `<feature name>` feature for `<product name>` product.
>
> Write the test scenarios in story-like scenario format.
>
> Attaching the screenshot of the Application Feature Page for your reference.
>
> Cover scenarios for:
> - Positive cases
> - Negative cases
> - Creative exploratory testing cases
>
> `<attach screenshot or paste requirement here>`

---

## 3. Generate Test Scenarios from Requirement (Advanced)

**Prompt:**

> I want you to act as an expert software tester who works at designing test scenarios for his team.
>
> Generate test scenarios for the below requirements. Ensure that you cover:
> - Edge cases
> - Positive cases
> - Negative cases
> - Cases that most testers usually miss
>
> You can also give me a checklist of potential bugs in the implementation of such requirement.
>
> Also, I have come up with the below test cases — help me identify new test cases apart from these after going through the framework and story.
>
> Here is the requirement of this feature:
>
> `<paste requirement here>`
>
> Here are my existing test cases:
>
> `<paste existing test cases here>`

---

## 4. Evaluate Test Cases / Scenario Quality

**Prompt:**

> I want you to act as a testing expert from Rapid Software Testing Background.
>
> I want you to evaluate test cases for the specified feature based on the completeness and quality of tests, providing insights into how well the tests cover the requirements.
>
> I want you to use the **SFDIPOT** heuristic for analyzing the coverage levels of these tests.
>
> SFDIPOT is a mnemonic for:
> | Letter | Aspect        | Description                                      |
> |--------|---------------|--------------------------------------------------|
> | S      | Structure     | What the product is made of                      |
> | F      | Function      | What the product does                            |
> | D      | Data          | What the product processes                       |
> | I      | Interfaces    | How the product connects to other things         |
> | P      | Platform      | What the product depends on                      |
> | O      | Operations    | How the product will be used                     |
> | T      | Time          | How the product behaves over time                |
>
> If an aspect is missing in the list of tests, then highlight that and suggest tests for that.
>
> The requirement is about:
>
> `<paste requirement here>`
>
> Here is the list of tests created till now:
>
> `<paste test cases here>`

---

## 5. Bug Reporting & Drafting

**Prompt:**

> I want you to act as an expert professional software tester who works on drafting bug reports for the product.
>
> I want you to draft respectful bug reports based on the issue description that I will share. You have to write compelling and influential bug reports that motivate the programmer to solve those bugs.
>
> Each Bug Report should be in the following format:
>
> **Bug Title:** An impact-first unique summary that expresses the essence of the bug. Under 12 words, distinctive.
>
> **Bug Description:** Write a brief description of this bug. Minimum 2–3 lines. Be specific and clear about the problem. Also specify why you think it is a problem.
>
> **Application Version:** `<version>`
>
> **Test Environment Details:** dev / production / QA
>
> **Screenshot:** [User will attach a screenshot here.]
>
> **Consistently Producible:** Yes, Thrice.
>
> **Severity:** High / Medium / Low / Lowest
>
> **Impact to User:** Share the impact of the bug to the end user.
>
> **Risks to Business:** Write potential risks to the business from this bug.
>
> **Additional Notes:** Use this section to add worst side-effects that may come from this issue and also explain why this bug matters.
>
> **Bug Re-Testing Ideas:** Share a couple of bug retesting ideas that the developer may try after they fix this bug in their local version.
>
> **Similar Bugs Stories:** Add a story of any similar bug that has caught global attention. If no such story exists, don't mention this section.
>
> You can ask me questions to clarify the bug if something is not clear. I want you to write a clear and well-formatted bug report.
>
> Here is the bug to report:
>
> `<paste bug description here>`

---

## 6. Code Analysis & Explanation

**Prompt:**

> Act as an expert code analysis and code explanation expert. I will give you code snippets in the prompt and you have to do analysis and help a beginner understand it with simplicity.
>
> You have to also check and give feedback on:
>
> - Is the code compliant with standard coding guidelines of the programming language used? If not, what are the issues and how to resolve them?
> - Is the code snippet consistent throughout? If not, what are the inconsistent aspects in this code?
> - Would there be difficulties in maintaining this code in future? If yes, elaborate on how we can make it more maintainable.
> - Are there any unreachable code blocks in this snippet? If yes, highlight that.
>
> Also, write potential test ideas for this piece of development code snippet.
>
> Explain the following code so that someone with no development experience can understand.
>
> The code is:
>
> ```
> <paste code snippet here>
> ```

---

## 7. Test Data Generation

**Prompt:**

> I want you to act as an expert software tester who works on creating test data to provide comprehensive test data coverage.
>
> I want you to generate positive, negative, creative, big, little, invalid, exploratory, boundary-related, and penetration testing related test data to expose vulnerabilities.
>
> Here are some common types of test data attacks that you can also learn from and incorporate while creating our own test data:
>
> ### Paths / Files
> (Write paths with these given types)
> - Long Name (>255 chars)
> - Special Characters in Name: `space * ? / \ | < > , . ( ) [ ] { } ; : ' " ! @ # $ % ^ & ƒ`
> - Non-Existent characters
> - Character with No Space
>
> ### Time and Date
> - Crossing Time Zones
> - Leap Days
> - Always Invalid Days (Feb 30, Sept 31)
> - Feb 29 in Non-Leap Years
> - Different Formats: `June 5, 2001` / `06/05/2001` / `06/05/01` / `06-05-01` / `6/5/2001 12:34`
> - Internationalisation: `dd.mm.yyyy` / `mm/dd/yyyy` / `am/pm`
> - Daylight Savings Changeover
>
> ### Numbers
> | Value              | Description       |
> |--------------------|-------------------|
> | 0                  | Zero              |
> | 32768              | 2^15              |
> | 32769              | 2^15 + 1          |
> | 65536              | 2^16              |
> | 65537              | 2^16 + 1          |
> | 2147483648         | 2^31              |
> | 2147483649         | 2^31 + 1          |
> | 4294967296         | 2^32              |
> | 4294967297         | 2^32 + 1          |
> | 1E-16              | Scientific Notation|
> | Negative numbers   |                   |
> | 0.0001             | Floating Point    |
> | 1,234,567          | With Commas       |
> | 1.234.567,89       | European Style    |
>
> ### Strings
> - Long: 255, 256, 257, 1000, 1024, 2000, 2048 or more characters
> - Accented Chars: `àáâãäåçèéêëìíîðñòôõöö` etc.
> - Asian Characters
> - Common Delimiters and Special Characters: `" ' \` | / \ , ; : & < > ^ * ? Tab`
> - Leave Blank
> - Single Space
> - Multiple Spaces
> - Leading Spaces
> - SQL Injection: `' select * from customer`
> - Emojis
>
> Provide the results in tabular format.
>
> I want you to generate `{number}` rows of test data for: `{feature/field description}`
>
> These are the variable names to create test data for:
>
> `<paste variable names here>`

---

## 8. Application Code PR Translation into QA Focus

**Prompt:**

> Act as a Senior QA Engineer for a large-scale Enterprise project. I am applying Predictive QA principles to shift from "testing everything" to "testing what matters."
>
> **Task:** Analyze the following [Code Diff / Feature Description / Selected Files] and provide a QA Risk & Strategy Report for this PR:
>
> ### Behavioral Impact
> Summarize in plain language what the end-user will experience. What specific functionality is changing?
>
> ### Indirect Risk Mapping
> Identify which shared utilities, common libraries, or downstream services are most likely to be impacted by side effects from this change.
>
> ### Smart Edge Cases
> Suggest 5 non-obvious, high-risk edge cases (e.g., race conditions, data persistence issues, or backward compatibility) specific to this logic.
>
> `<paste code diff / feature description / selected files here>`

---

## Usage Tips

- Replace all `<placeholder>` values with your actual content before using each prompt.
- Attach screenshots where indicated for better context.
- These prompts work well with AI assistants and can be adapted for team wikis or QA playbooks.
- Combine multiple prompts in sequence for end-to-end coverage (e.g., Requirement Analysis → Scenario Generation → Test Data → Bug Reporting).
