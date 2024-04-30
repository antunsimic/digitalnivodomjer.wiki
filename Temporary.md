cargo doc --open  # Generates documentation and opens it in a browser
cargo test       # Runs both your unit tests and doc-tests


### Task: Implement a Rust Function with Comprehensive Documentation and Testing

**Objective:**
Create a Rust function that calculates the factorial of a number and includes comprehensive documentation tests, regular unit tests, and tests for expected panics. Use this opportunity to apply your understanding of Rust's testing and documentation capabilities as learned from the provided material.

**Function Requirements:**
- Name the function `factorial`.
- It should take an unsigned integer (`u32`) as input and return its factorial as a `u64`.
- The function should panic if the input is greater than 20 to prevent overflow issues with the return type.

**Documentation Requirements:**
- Write a short summary line, followed by a more detailed explanation.
- Include examples and a section that describes when the function will panic.

**Testing Requirements:**
- Write a unit test to verify correct output for a few input values (e.g., 5, 10).
- Include a test that ensures the function panics as expected when the input is greater than 20.

**Development Setup:**
1. Define the factorial function in a library.
2. Use Markdown within documentation comments to describe the function.
3. Implement `#[cfg(test)]` mod with necessary unit tests.
4. Use the `#[should_panic]` attribute where appropriate.

**Expected Documentation and Code Structure:**

```rust
/// Calculates the factorial of a given number.
///
/// This function takes an unsigned integer and returns the factorial of the number as a `u64`.
/// It panics if the input is greater than 20 to prevent overflow issues.
///
/// # Examples
///
/// ```
/// let five_factorial = doccomments::factorial(5);
/// assert_eq!(five_factorial, 120);
///
/// let ten_factorial = doccomments::factorial(10);
/// assert_eq!(ten_factorial, 3628800);
/// ```
///
/// # Panics
///
/// Panics if the number is greater than 20.
///
/// ```rust,should_panic
/// // This will panic because the input is too large
/// doccomments::factorial(21);
/// ```
pub fn factorial(n: u32) -> u64 {
    if n > 20 {
        panic!("Input is too large and may cause overflow");
    }
    (1..=n).map(u64::from).product()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_factorial() {
        assert_eq!(factorial(5), 120);
        assert_eq!(factorial(10), 3628800);
    }

    #[test]
    #[should_panic(expected = "Input is too large and may cause overflow")]
    fn test_factorial_panic() {
        factorial(21);
    }
}
```

**Instructions for Running Tests:**
- Use `cargo test` to run all tests, including documentation and unit tests.
- Ensure all tests pass without any modifications outside of the provided setup.

This task checks your understanding of Rust's testing frameworks, the ability to document using Markdown within code, and handling edge cases through panics.