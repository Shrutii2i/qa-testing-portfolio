# QA study notes: testing types and regression

Quick study reference for software QA. Testing categories can overlap: one test may be functional, black-box, manual and regression at the same time.

## 1. Testing levels — what are we testing?

- **Unit:** One small function or component, such as ZIP-code validation.
- **Integration:** How components communicate, such as a form sending data to an API.
- **System:** The whole application working together.
- **Acceptance (UAT):** Whether the software meets the user's or business's needs.

## 2. Testing types — what are we checking?

- **Functional:** Does the feature do what it should? Example: a valid ZIP code is accepted.
- **Non-functional:** How well does it work? Example: response time, accessibility, security and browser compatibility.
- **Smoke:** Check critical features quickly to decide if a build is ready for deeper tests.
- **Sanity:** Check a small changed area quickly after a fix or minor update.
- **Confirmation / retesting:** Check that the specific reported defect is fixed.
- **Regression:** Check that features that worked before still work after a change.

## 3. Test design — how do we test?

- **Black-box:** Test inputs and outputs without relying on internal code.
- **White-box:** Design tests using internal code or logic.
- **Gray-box:** Use some knowledge of the system's internals.
- **Positive / negative:** Use valid data to check success; invalid data to check error handling.
- **Boundary value analysis (BVA):** Check values around limits (e.g., 4, 5 and 6 characters for a five-character field).
- **Equivalence partitioning:** Divide inputs into groups expected to behave alike; test representative values.
- **Exploratory:** Learn, design and run tests as you investigate the application.
- **Manual / automated:** A person executes tests or a script executes them. Either can be used for regression.

## 4. Regression testing — common approaches

Regression labels vary by team; the list below is a practical grouping, not an official universal taxonomy.

- **Unit:** Retest the changed component and its existing behaviors.
- **Partial:** Check the changed module plus connected areas.
- **Selective:** Choose existing test cases based on likely impact and risk.
- **Complete:** Check the whole application after a significant change.
- **Retest-all:** Re-run the entire existing regression suite; overlaps with complete regression.
- **Corrective:** Reuse existing cases when requirements remain the same, such as after refactoring.
- **Progressive:** Add or update tests when requirements or features change; test old and new behavior.

## 5. Example: ZIP-code validation (Lab 1)

- **Defect:** Assume the form accepts a four-character ZIP code when five are required.
- **Confirmation:** After the fix, repeat the four-character test; expect rejection.
- **Regression:** Verify valid five-character ZIP codes still pass and related form submission and error messages still work.
- **Remember:** Smoke = can we test this build? Sanity = does the changed area work? Retesting = is the bug fixed? Regression = did the fix break anything else?

## References

- [ISTQB Certified Tester Foundation Level syllabus (v4.0.1), sections 2.2 and 4](https://istqb.org/wp-content/uploads/2024/11/ISTQB_CTFL_Syllabus_v4.0.1.pdf)
- [IBM — What is regression testing?](https://www.ibm.com/think/topics/regression-testing)
- [IBM — What is software testing?](https://www.ibm.com/think/topics/software-testing)
