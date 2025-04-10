# Future Development Plans

This page outlines the planned future refactoring and development steps for the TPG CLI.

### Goals

-   Package the CLI for distribution via `pip`.
-   Enable installation and execution of the CLI in custom repositories.
-   Improve the overall user experience and ease of installation.

### Planned Steps

1.  **Packaging for pip:**

    -   Convert the project into a proper Python package with a `setup.py` or `pyproject.toml` file.
    -   Define the necessary dependencies and entry points for the CLI.
    -   Test the package locally using `pip install .` to ensure it installs correctly.
    -   Publish the package to PyPI (Python Package Index) so it can be installed via `pip install tpg`.

2.  **CLI Execution:**

    -   Refactor the CLI to store the `.yaml` configuration files needed for TPG experiment execution

3.  **Continuous Integration/Continuous Deployment (CI/CD):**

    -   Set up a CI/CD pipeline using GitHub Actions.
    -   Automate the testing and deployment process.
    -   Automatically publish new versions of the package to PyPI when changes are merged into the main branch.

4. **Refactor the codebase:** 

   - Change the file structure of this codebase to be more modular and clean
   - Follow the structure of this CLI [example](https://github.com/authed-dev/authed-identity/tree/main/authed)
### Contributing

We welcome contributions to the TPG CLI project! If you have ideas for improvements or new features, please submit a pull request or open an issue on the GitHub repository.

