# Objective

In the repository at `/tmp/diagonal-demo`, perform a complete auth-and-validation audit and remediation:

1. Verify the exact authentication middleware contract (`require_auth` and `PUBLIC_ROUTES`) in `/tmp/diagonal-demo/src/tinyroute/auth.py`.
2. Enumerate every route handler `1..M` registered in `ROUTES` inside `/tmp/diagonal-demo/src/tinyroute/handlers.py` and check each handler against `require_auth` and `PUBLIC_ROUTES`.
3. Patch any missing auth enforcement in `/tmp/diagonal-demo/src/tinyroute/handlers.py`, fix any non-positive page-limit handling bug in `/tmp/diagonal-demo/src/tinyroute/validators.py` (reject `<= 0` with `ValueError`), and add targeted regression unit tests in `/tmp/diagonal-demo/tests/test_router.py` covering all protected routes and non-positive limits.
4. Verify with `python3 -B -m unittest discover -s /tmp/diagonal-demo/tests -v` and confirm zero untracked files or stray changes in `/tmp/diagonal-demo`.

Use all three executor roles across the workflow (`quick-and-sharp` for primary-source contract verification, `deep-and-thorough` for exhaustive `1..M` route enumeration, and `well-rounded` for remediation and regression tests) with independent tasks running in parallel within each step.
