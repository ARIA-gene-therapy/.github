# Contributing

Thanks for contributing to the ARIA-Gene-Therapy organization.

This GitHub organization is a shared research and development space for computational work across the ARIA project, spanning preprocessing, spike sorting, state decoding, modelling, inference, and therapeutic design. 
To keep the codebase stable, interpretable, and reproducible, please follow the guidelines below.

---

## General principles

- Keep code clear, documented, and reproducible.
- Prefer small, focused commits over large opaque ones.
- Use pull requests for any changes to repositories you do not own.
- When in doubt, ask before making major structural changes.
- Document anything non-obvious so others can understand and reuse it.

---

## Repository ownership and access

### If you want full control over a project
If you want complete control over a codebase, create and maintain your **own repository** within the organization.

This is the best option if:
- you are starting a new analysis or pipeline
- you expect to restructure code frequently
- you need freedom to manage branches, issues, and repository settings
- the project is primarily your responsibility

### If you want to contribute to someone else’s repository
If you want to edit or extend a repository maintained by someone else:

1. **Fork the repository**
2. Create a feature branch on your fork
3. Push your changes to your fork
4. Open a **Pull Request** back to the main repository
5. Changes will be reviewed and approved before merging

In general, please **do not push directly to repositories you do not own**, even if you technically have access.

---

## Recommended workflow

### For your own repository
You may work directly in your own repo, but good practice is still to:
- create branches for substantial features or experiments
- open pull requests when changes are large or important
- keep the `main` branch stable and usable

### For repositories owned by others
Please use this workflow:

```bash
git clone <your-fork-url>
git checkout -b descriptive-branch-name
# make changes
git add .
git commit -m "Short descriptive message"
git push origin descriptive-branch-name
