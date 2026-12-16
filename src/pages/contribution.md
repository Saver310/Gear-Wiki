# Contribution Guidelines
This page covers the do's and don'ts for contributing to Gear Station.


Summary:
- [How 2 Space Station](#how-2-contribute)
- [Code Conventions](#code-conventions)
- [PR Guidelines](#pr-guidelines)

## How 2 Space Station
If you are completely new to Space Station 14's codebase, it is suggested that you read the following pages:
1. Wizden's documentation:
    - [Introduction to SS14 By Example](https://docs.spacestation14.com/en/ss14-by-example/introduction-to-ss14-by-example.html)
    - [Git for the SS14 Developer](https://docs.spacestation14.com/en/general-development/setup/git-for-the-ss14-developer.html#git-for-the-ss14-developer)
    - [Setting up a Development Environment](https://docs.spacestation14.com/en/general-development/setup/setting-up-a-development-environment.html)
2. [STARLIGHT's developer guides](https://docs.starlight.network/doc/developer-guides-Hf0UsFaugc)

**If you ever have any questions, feel free to ask in the Gear Station Discord.**

## Code Conventions
This section is a brief summary of [STARLIGHT](https://docs.starlight.network/doc/codebase-conventions-j8BI5H4vDy) and [Wizden's](https://docs.spacestation14.com/en/general-development/codebase-info/conventions.html) codebase conventions. Make sure to give them a read as well.

Gear is focused on being accessible for anyone to learn, so quality may not be as rigorously enforced as in other forks. This does not mean you can PR anything, however. 

0. Licensing
    - All code must be licensed under the MIT license.
1. [Artificial Intelligence](https://github.com/gear-station/Gear-Station#ai-generated-contributions-disclaimer):
    - Gear Station does not accept AI-generated contributions.
        - Low quality contributions that are obviously written by AI will be rejected. 
        - Know what your code does and why it does it.
    - Using Artificial Intelligence to generate your PR's description or any user-facing content will result in instant denial.
2. Namespaces
    - Put all new and original content under the _Gearstation namespace.
    - When porting, keep the changes in their original namespace unless significantly altered.
    - When altering code outside of the _Gearstation namespace, put appropriate comments.
        - ```Gear - [change]``` for single line changes
        - ```Gear-start - [change]``` and ```Gear-end - [change]``` for multiline changes.
3. Comments
    - Comment your code. Please.
    - Consider readability when writing code. Do not respond to the siren's call of having everything on one line.


## PR Guidelines
### For contributors:
1. Follow the format:
    - Do not add new sections to the format.
    - Include media if possible.
    - Add a changelog for every user-facing change.
2. Reasoning
    - Pull requests must have a valid reason to be added.
    - Consider making a post in the suggestions thread or discussing the change in the general chat before making it.
3. Seperate PRs
    - Do not make one PR for multiple unrelated changes.
4. TEST!!!
    - Before submitting, test rigorously.
5. PR Comments
    - Anyone is allowed to comment on Pull Requests.

### For maintainers:
1. Don't self merge
    - Have another pair of eyes review your PR.
    - Hotfixes are exempt from this.
2. Actually read the damn thing.
    - Don't merge before reviewing the changes. Obviously.
3. Squash when merging