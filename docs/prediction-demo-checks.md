# Check one waitlist prediction with seeded data

For the code path behind this check, see the [walkthrough](prediction-demo.md).

1. Start the local stack according to the README. Use its sample prediction request with the local endpoint.
2. Check that the response contains the documented probability and verdict fields. Repeat with a small, intentional input change and record what you observe.
3. When inspecting the prediction code, identify which branch uses a trained artifact and which uses fallback behavior. Label the branch you exercised when reporting a result.

## Expected result

The local service should return the documented response structure for a valid fixture. A working response demonstrates the service path, while evaluation quality depends on the training data and split.

## References

- [Prediction request and response schema](../backend/routes/predict.py)
