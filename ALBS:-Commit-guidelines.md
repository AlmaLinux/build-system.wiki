## Introduction

In order to make our commit messages consistent across all repositories around the AlmaLinux Build System, we'd like to provide some guidelines around this topic. This way, every contributor could use this document to make commits that:
* Make sense (grammatically)
* Are meaningful/clear enough -> describe the change(s) made to the code
* Include references to Github issue (whenever possible)
* Include references to fixed (or resolved) issue(s)

This guide also aims to cover not only atomic commits made by contributors but also how merge commits must be performed.

## Commit messages

For this first iteration, we aim to focus on these main two goals:
* Commit messages must be precise about the changes made. This is, other developer who is familiar to the code understands what happened in that commit.
* A person can identify the ticket in Github that motivated such change. This is, to the extent possible, there is a link in the commit message pointing to the github issue that the commit(s) fixed or resolved.

__Remember__, these goals apply to both _regular_ and _merge_ commits.

### Structure

Depending on the context, a commit message might have specific needs in different situations, i.e.:
* There is only a single commit that fixes a single issue
* When there is a list of meaningul commits that fixes one or several issues at a time
* When there's no issue involved

Even if we don't want to be very pedantic about how commits look like (unless we decide to strengthen the policy for other reasons), we'd like to be more or less consistent with the goals described above.

### A very detailed commit message

```
Short (72 chars or less) summary (#30)

More detailed explanatory text. Wrap it to 72 characters. The blank
line separating the summary from the body is critical (unless you omit
the body entirely).

Further paragraphs come after blank lines.

- Bullet points are okay, too.
- Typically a hyphen or asterisk is used for the bullet, followed by a
  single space. Use a hanging indent.

If want to add references to fixed or resolved issue(s), do it at the end
- Fixes (or Resolves) https://github.com/AlmaLinux/build-system/issues/80
```

Ideally, every commit message should look like this, but we try to be flexible enough.

#### Summary

`Short (72 chars or less) summary (#30)`

* `Short (72 chars or less) summary`
  * Keep it meaningful in a short way. Remeber that you can add more details later.
  * Using the imperative or simple past tenses is acceptable, but please be consistent.
* `(#123)`
  * It's optional, and can be used only when the commit message is short enough to fit in 72 characters.
  * You can also use `(Fixes #123)`, `(Resolved #123)` or whatever that follows [Github's autolinked references docs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls) as long as it fits.

#### Body

```
More detailed explanatory text. Wrap it to 72 characters. The blank
line separating the summary from the body is critical (unless you omit
the body entirely).

Further paragraphs come after blank lines.

- Bullet points are okay, too.
- Typically a hyphen or asterisk is used for the bullet, followed by a
  single space. Use a hanging indent.
```

Here you can add as much details as you want on the commit message. Just remember:
* The body is optional if the subject is enough to describe the commit
* Wrap lines to 72 characters
* Using the imperative or simple past tenses is acceptable, but please be consistent
* Feel free to describe what you think it's worth being described as if you were your colleague (that is more or less familiar to the code) that would like to unerstand what happened by just reading a few lines

#### Footer

```
If want to add references to fixed or resolved issue(s), do it at the end
- Fixes (or Resolves) https://github.com/AlmaLinux/build-system/issues/80
```
If have not referenced issues in the subject, then they can be added here.
Remember:
* Not having referenced issues is a possibility in case of dependency version updates and so on
* Can use `*` or `-` for the list of references
* Although using Github's abbreviations is okay, we privilege using the full URL as it will be meaningful if somebody is not reading the commit message through Github's interface.


### Everyday Use cases

#### The simplest commit message

```
Fixed create_module_by_payload (#123)
```

As you can see, simple commit messages like this one are ok. Even if not providing a good description in the commit message, it:
* describes that there was a fix in `create_module_by_payload`
* references a github issue (`#123`)

However, this structure might not fit as `#123` will refer to issues/pull request within the same repository. That reference needs to be more specific.

#### A tad more complex one

```
Added some missing AlmaLinux beta repositories

We are adding missing AlmaLinux 8 RT repos for s390x and ppc64le
Also, adding aarch64 NFV repos for AlmaLinux 9

Resolves https://github.com/AlmaLinux/build-system/issues/80
```

#### A little bit about merge commits

Some commits might not be meaningul, others might not include references, follow the same structure or are not fully descriptive. Since 99% of the time we merge pull requests (hereinafter PRs), we should add the relevant data in the mere commit message. By relevant data we understand the branch the code is coming from and the information we would like to know about the commits as described earlier in the document.


##### Single commit PRs

Sometimes, a PR has a single and meaningful commit message that doesn't require to reference an issue, i.e.:

`Bump Pydantic from 1.10.7 to 1.10.8`

In this case, we can do a _squash and merge_ for the commit to end up in the repository in the following way:

`Bump Pydantic from 1.10.7 to 1.10.8 (#562)`

You can also _create a merge commit message_ this way.

```
Merge pull request #562 from javihernandez:pydantic-1.10.8

Bump Pydantic from 1.10.7 to 1.10.8
```

Of course, and as always, ensure that if the change is motivated by a Github issue, please do add a reference in the commit message as described in the previous section of the document.

##### Several commits PRs

Usually, PRs involve more than one single commit. Ideally, they all should follow the structure described through this document, but sometimes this is not the case. We can see commit messages like:
* `Addressed review comments`
* `Fixed typo`
* etc

Which, for obvious reasons, do not provide a lot of information about the commit. For this reason, all our _merge commit messages_ must:
* Reference the branch being merged
* Reference the pull request

As optional things to add, _merge commit messages_ can also (and we encourage to) include:
* Highlight, description or main goal of the PR
* Add references to fixed or resolved issues as described earlier

## References

This a a list of resources that we have checked (considered, read) to get inspired about creating these guidelines.

* [Conventional commits dot org specification](https://www.conventionalcommits.org/en/v1.0.0/)
* [Dev.to guide to perfecting pull requests](https://dev.to/karaluton/a-guide-to-perfecting-pull-requests-2b66)
* [Dev.to simple convention for naming branches and commits](https://dev.to/varbsan/a-simplified-convention-for-naming-branches-and-commits-in-git-il4)
* [Freecodecamp's guide on writing good commit messages](https://www.freecodecamp.org/news/writing-good-commit-messages-a-practical-guide/)
* Popular community-contributed gists found on github
  * [ericavonb](https://gist.github.com/ericavonb/3c79e5035567c8ef3267)
  * [rishavpandey43](https://gist.github.com/rishavpandey43/84665ffe3cea76400d8e5a1ad7133a79)
  * [robertpainsi](https://gist.github.com/robertpainsi/b632364184e70900af4ab688decf6f53)
* [Github's autolinked references docs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/autolinked-references-and-urls)

