The Justbump tool analyzes the semantic commit messages you push, creating an automatic version number. It commits the version information it creates to the VERSION file in the repository.

### Installation

Just hit the "Install" button at https://github.com/apps/justbump

### Configuration

No need to configure for Justbump

### Usage

To use Justbump, you just need to act under certain rules called Semantic Commit or Conventional Commits. 

##### Semantic Commit Messages

Using Semantic Commit messages makes you a better programmer. Today, this simple and effective systematic almost represents the head of Continuous Integration.

#### Examples

```
feat: new big feature
^--^  ^------------^
|     |
|     +-> summary of message
|
+-------> Type: chore, docs, feat, fix, refactor, style, test, ci, build
```

- `fix`: a commit of the type fix patches a bug in your codebase (this correlates with **PATCH** in semantic versioning).
- `feat`: a commit of the type feat introduces a new feature to the codebase (this correlates with **MINOR** in semantic versioning).
- `BREAKING CHANGE`: a commit that has a footer BREAKING CHANGE:, or appends a ! after the type/scope, introduces a breaking API change (correlating with **MAJOR** in semantic versioning). A BREAKING CHANGE can be part of commits of any type.

Examples:

Breaking change;

```
feat: allow provided config object to extend other configs

BREAKING CHANGE: `extends` key in config file is now used for extending other config files
```

Feature with scope;

```
feat(lang): add polish language
```

References:

- https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716
- https://www.conventionalcommits.org/
- https://seesparkbox.com/foundry/semantic_commit_messages
- http://karma-runner.github.io/1.0/dev/git-commit-msg.html

### Semantic Versioning 

Justbump follows the Semantic Versioning ([semver.org](https://semver.org/))  documentation. specification is authored by [Tom Preston-Werner](https://tom.preston-werner.com/), inventor of Gravatar and cofounder of GitHub.

```
major.minor.patch-prerelease+build
```

Examples:

- 0.1.10-beta.1
- 1.10.1
- 2.5.18-RC.2+big-feature

### Contact

Oğuzhan YILMAZ - aspsrc@gmail.com