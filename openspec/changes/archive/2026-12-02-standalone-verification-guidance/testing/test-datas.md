# Test Data and Execution

The child regression suite creates disposable OpenSpec projects with the bundled develop-driven schema and synthetic YAML in both filename variants. Run `node --test tests/openspec-guidance.test.cjs` from the child checkout with OpenSpec on PATH. The suite checks parsed instruction JSON, configuration bytes, input comments and user guidance, and error outcomes. Fixtures are removed after each test.
