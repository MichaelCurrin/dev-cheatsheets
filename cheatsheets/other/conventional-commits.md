# Conventional Commits

About the standard for writing commit messages. These can be validated with tools like commitlint and even auto-generated - see [Auto Commit Message](https://github.com/MichaelCurrin/auto-commit-msg) for VS Code.

<!-- TODO move out to another area -->

## Overview 

From the homepage:

> A specification for adding human and machine readable meaning to commit messages

```
<type>[optional scope]: <description>

[optional body]

[optional footer]
```

### Resources

- [Conventional Commits](https://www.conventionalcommits.org/) homepage
    - See this to learn more on writing Conventional Commits messages. The _Summary_ section covers the prefixes used here.
- [Commit Message Format](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#commit)
    - In the Angular Contributing doc. The standard came out of Angular.
- Emojis
    - [Gitmoji](https://gitmoji.dev/) site
       - For a standard of using emojis in commits. 
    - [Git log emoji](https://github.com/MichaelCurrin/emoji-resources/blob/main/git-log-emoji.md)
       - An alias I came up with to prettify your commit log view without actually inserting emojis into commit messages.
- [udacity.github.io/git-styleguide](https://udacity.github.io/git-styleguide/)


## Type

A prefix for the commit message describing the type of the change.

### Type values allowed

This should be only one of the types defined in the standard.

I've grouped them as they make sense to me.

- Core
    - `feat` - feature
    - `fix`
    - `style`
    - `refactor`
    - `build` - a change in the build system.
    - `perf` - performance
- Supplemental (the app can still run locally without these)
    - `ci` - changes to the CI.
    - `docs` - changes to documentation files or docs in code.
    - `test` - relating to running tests.
- `chore` - changes to configs, file renames or moves, changes to dependencies.
- `revert`

Check these pages to see officially allowed types.

- [Type](https://github.com/angular/angular/blob/master/CONTRIBUTING.md#type) section on the Angular repo. This is linked from the Conventional Commits website as "Angular Convention". It explains what `build` etc. means.
- [Allowed types](https://github.com/conventional-changelog/commitlint/tree/master/%40commitlint/config-conventional#type-enum) defined in the docs of the `config-conventional` section of the `commitlint` repo. This presumably works closely or exactly to the Angular standard.

### Resources

Here are some less official guides for more help.

- [seesparkbox.com/foundry/semantic_commit_messages](https://seesparkbox.com/foundry/semantic_commit_messages)
- [hackwild.com/article/semantic-git-commits](https://hackwild.com/article/semantic-git-commits/)
- [karma-runner.github.io/1.0/dev/git-commit-msg.html](https://karma-runner.github.io/1.0/dev/git-commit-msg.html)

### Examples

Here is an example of the feature type used as a prefix.

```
feat: add foo
```

A documentation change:

```
docs: fix typo in foo.md and bar.md
```

From the docs:

> Commits MUST be prefixed with a type, which consists of a noun, feat, fix, etc., followed by a colon and a space.


## Scope

The standard defines use of an optional scope, which is used in additional to the required type.

From the docs:

> An optional scope MAY be provided after a type.
>
> A scope is a phrase describing a section of the codebase enclosed in parenthesis.
>
> e.g. 'fix(parser):'

This would be specific to a particular project, so you cannot know the generalize scopes for all projects. The standard says you should agree in your team what the scopes would be. Perhaps based on features, projects or directories.

I believe there are some scope values which do generalize well.

All dependency changes can have scope of `deps`.

Some possible examples.

```
build(deps): upgrade packages
style(deps): remove whitespace in requirements.txt
fix(deps): correct typo in package.json package name
```

Perhaps updating test dependencies would be under test rather than build.
