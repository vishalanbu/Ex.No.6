# EXPERIMENT NO. 06
## AI-ASSISTED PROGRAMMING AND DEBUGGING

**Project Title:** Beam Stress and Safety-Factor Analyzer

**Programming Languages:** Python, C and Java

### 1. AIM

To develop an engineering-based calculator using AI-assisted programming. The project calculates beam stress and factor of safety using Python, C and Java. It also demonstrates how AI can help generate code, identify errors, improve program quality and perform testing.

### 2. INTRODUCTION

Programming is an important part of solving engineering problems. AI tools can help programmers write code, understand errors and improve their programs.

In this experiment, we develop a Beam Stress Analyzer. It accepts force, cross-sectional area and allowable stress as inputs. Using these values, the program calculates axial stress and factor of safety.

The same problem is implemented using three programming languages to compare their outputs and behaviour.

### 3. PROBLEM DESCRIPTION

Develop a program that calculates the stress produced in a beam when an axial force is applied.

**Input values:**
- Axial force (N)
- Cross-sectional area (mm²)
- Allowable stress (MPa)

**Mathematical formulas:**

Axial Stress:

Stress = Force / Area

Factor of Safety:

FOS = Allowable Stress / Calculated Stress

**Decision:**
- If FOS is greater than or equal to 1.5, display SAFE.
- If FOS is less than 1.5, display REVIEW.

The value 1.5 is only an illustrative threshold for this academic project, not an engineering safety standard.

### 4. OBJECTIVES

1. Understand AI-assisted programming.
2. Generate programs using different programming languages.
3. Use effective prompts to obtain suitable code.
4. Identify and correct programming errors.
5. Improve code readability and performance.
6. Perform unit testing and debugging.
7. Compare manual programming with AI-assisted programming.
8. Understand time and space complexity.

### 5. WORKING PRINCIPLE

The program follows these steps:

1. Collect the required input values.
2. Check whether the inputs are valid.
3. Calculate the axial stress.
4. Calculate the factor of safety.
5. Compare the result with the threshold value.
6. Display the final decision.

### 6. PROMPT ENGINEERING

The following prompts are used to develop the project step by step.

**Prompt 1 – Understanding the problem**

Act as an engineering programming teacher. Explain how to calculate axial stress and factor of safety using force, area and allowable stress. Explain the formulas with a simple example.

**Expected output:** Explanation of the formulas, units and calculation method.

**Prompt 2 – Requirement preparation**

Prepare the functional requirements for a Beam Stress Analyzer. Include input validation, calculation, output and safety-factor checking.

**Expected output:** A clear list of project requirements.

**Prompt 3 – Python code generation**

Write a Python program to calculate axial stress and factor of safety. Include input validation, error handling and a clear final result.

**Expected output:** A working Python calculator.

**Prompt 4 – C code generation**

Convert the same Beam Stress Analyzer into C language. Use double data types and validate the input values.

**Expected output:** A C program with equivalent calculation logic.

**Prompt 5 – Java code generation**

Create a Java application for calculating beam stress and factor of safety. Use methods and proper exception handling.

**Expected output:** A Java implementation of the calculator.

**Prompt 6 – Debugging**

Check the generated programs for calculation mistakes, invalid inputs, division by zero and incorrect output. Suggest corrections.

**Expected output:** Identified errors and suitable solutions.

**Prompt 7 – Code improvement**

Improve the generated programs by using simple functions, meaningful variable names and proper validation.

**Expected output:** Cleaner and more maintainable code.

**Prompt 8 – Testing**

Prepare test cases for normal values, zero values, negative values and invalid inputs. Show the expected results.

**Expected output:** A test-case table for checking program correctness.

### 7. PYTHON IMPLEMENTATION

**Program:**

```python
MIN_FOS = 1.5

def analyze_stress(force, area, allowable):
    if any(isinstance(x, bool) or not isinstance(x, (int, float))
           for x in (force, area, allowable)):
        raise TypeError("Inputs must be numeric")

    if not all(map(lambda x: __import__('math').isfinite(x),
                   (force, area, allowable))):
        raise ValueError("Inputs must be finite")

    if force <= 0 or area <= 0 or allowable <= 0:
        raise ValueError("Values must be positive")

    stress = force / area
    fos = allowable / stress

    decision = "SAFE" if fos >= MIN_FOS else "REVIEW"

    return stress, fos, decision


print("BEAM STRESS ANALYZER")

force = float(input("Enter force (N): "))
area = float(input("Enter area (mm2): "))
allowable = float(input("Enter allowable stress (MPa): "))

stress, fos, decision = analyze_stress(
    force, area, allowable
)

print("Calculated Stress:", round(stress, 4), "MPa")
print("Factor of Safety:", round(fos, 4))
print("Final Decision:", decision)
```

**Execution:** `python stress_analyzer.py`

### 8. C IMPLEMENTATION

**Program:**

```c
#include <stdio.h>
#include <math.h>

#define MIN_FOS 1.5

int main() {
    double force, area, allowable;
    double stress, fos;

    printf("BEAM STRESS ANALYZER\n");

    printf("Enter force (N): ");
    if (scanf("%lf", &force) != 1)
        return 1;

    printf("Enter area (mm2): ");
    if (scanf("%lf", &area) != 1)
        return 1;

    printf("Enter allowable stress (MPa): ");
    if (scanf("%lf", &allowable) != 1)
        return 1;

    if (!isfinite(force) || !isfinite(area) ||
        !isfinite(allowable) ||
        force <= 0 || area <= 0 || allowable <= 0) {
        printf("Invalid input values\n");
        return 1;
    }

    stress = force / area;
    fos = allowable / stress;

    printf("Calculated Stress: %.4f MPa\n", stress);
    printf("Factor of Safety: %.4f\n", fos);

    if (fos >= MIN_FOS)
        printf("Final Decision: SAFE\n");
    else
        printf("Final Decision: REVIEW\n");

    return 0;
}
```

**Compilation:** `gcc stress_analyzer.c -o stress_analyzer -lm`

**Execution:** `./stress_analyzer`

### 9. JAVA IMPLEMENTATION

**Program:**

```java
import java.util.Scanner;

public class StressAnalyzer {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        double force, area, allowable;
        double stress, fos;

        System.out.println("BEAM STRESS ANALYZER");

        System.out.print("Enter force (N): ");
        force = sc.nextDouble();

        System.out.print("Enter area (mm2): ");
        area = sc.nextDouble();

        System.out.print("Enter allowable stress (MPa): ");
        allowable = sc.nextDouble();

        if (!Double.isFinite(force) ||
            !Double.isFinite(area) ||
            !Double.isFinite(allowable) ||
            force <= 0 || area <= 0 || allowable <= 0) {

            System.out.println("Invalid input values");
            sc.close();
            return;
        }

        stress = force / area;
        fos = allowable / stress;

        System.out.printf(
            "Calculated Stress: %.4f MPa%n", stress);

        System.out.printf(
            "Factor of Safety: %.4f%n", fos);

        if (fos >= 1.5)
            System.out.println("Final Decision: SAFE");
        else
            System.out.println("Final Decision: REVIEW");

        sc.close();
    }
}
```

**Compilation:** `javac StressAnalyzer.java`

**Execution:** `java StressAnalyzer`

### 10. SAMPLE OUTPUT

**Sample input:**

- Force = 30000 N
- Area = 200 mm²
- Allowable stress = 150 MPa

**Calculation:**

Stress = 30000 / 200 = 150 MPa

FOS = 150 / 150 = 1.00

**Expected output:**

```text
BEAM STRESS ANALYZER

Enter force (N): 30000
Enter area (mm2): 200
Enter allowable stress (MPa): 150

Calculated Stress: 150.0000 MPa
Factor of Safety: 1.0000
Final Decision: REVIEW
```

### 11. DEBUGGING PROCESS

Debugging is the process of finding and correcting errors in a program.

| Error | Correction |
|---|---|
| Area is zero | Reject zero area |
| Negative force | Validate positive values |
| Invalid text input | Check input type |
| Division by zero | Validate before calculation |
| Incorrect formula | Use the correct mathematical formula |
| Non-finite values | Check for NaN and infinity |
| Different thresholds | Use the same threshold in all languages |

### 12. OPTIMIZATION TECHNIQUES

The following improvements are used:

1. Use meaningful variable names.
2. Avoid unnecessary repeated calculations.
3. Validate inputs before performing calculations.
4. Separate calculation and input operations.
5. Use appropriate data types.
6. Display clear error messages.
7. Reuse the same calculation logic wherever possible.

### 13. TIME AND SPACE COMPLEXITY

The program performs a fixed number of calculations and validation operations.

| Operation | Complexity |
|---|---|
| Input validation | O(1) |
| Stress calculation | O(1) |
| Factor-of-safety calculation | O(1) |
| Final decision | O(1) |
| Total time complexity | O(1) |
| Auxiliary space complexity | O(1) |

**Explanation:** The program uses a fixed number of variables. Therefore, its time and auxiliary space complexity are constant.

### 14. TESTING

Testing is performed to check whether the program gives correct results for different inputs.

| Test case | Input condition | Expected result |
|---|---|---|
| 1 | Normal positive values | Correct calculation |
| 2 | Zero force | Invalid input |
| 3 | Zero area | Invalid input |
| 4 | Negative area | Invalid input |
| 5 | Negative force | Invalid input |
| 6 | FOS = 1.5 | SAFE |
| 7 | FOS below 1.5 | REVIEW |
| 8 | Invalid text input | Input error |

Testing should be performed by compiling and executing each program. The expected results are test criteria, not claims of completed execution.

### 15. MANUAL CODING VS AI-ASSISTED CODING

| Manual coding | AI-assisted coding |
|---|---|
| Code is written by the programmer | AI helps generate code |
| Requires more independent typing | Can produce a first draft quickly |
| Errors are found manually | AI can suggest possible corrections |
| Programmer creates test cases | AI can suggest test cases |
| Documentation is prepared manually | AI can help prepare documentation |

**Advantages of AI-assisted programming:**

- Saves development effort.
- Helps understand programming concepts.
- Suggests debugging solutions.
- Supports multiple programming languages.
- Helps prepare test cases and documentation.

**Limitations:**

- AI-generated code may contain mistakes.
- Generated solutions need human verification.
- Programmers must understand the code.
- Testing is necessary before using the program.

### 16. RESULT

The Beam Stress and Safety-Factor Analyzer was designed using AI-assisted programming concepts. The project demonstrates how Python, C and Java can be used to perform the same calculation. Prompt engineering, debugging, optimization, complexity analysis and testing were included in the experiment.

