[![process](https://user-images.githubusercontent.com/12231216/171231273-70156a48-a186-4ae7-bc5a-cf098f632f5e.png)](https://user-images.githubusercontent.com/12231216/171231273-70156a48-a186-4ae7-bc5a-cf098f632f5e.png)

# House Rules

## Branching

All enhancement and bug fix branches are made from the **main** branch, and they should be named with the [kebab case](https://betterprogramming.pub/string-case-styles-camel-pascal-snake-and-kebab-case-981407998841) version of the GitHub issue they are related to. Using the following format:

"**#{issue number}-**{issue title}"

**Example** 

"**#1-**_setup-react-project_"

## Commit Messages

Commit messages should be prefixed with the GitHub issue they correspond to:

"**#{issue number}** - {commit message}"

**Example** 

"**#1** - _setting up project with create-react-app_"

## Code Quality

All code should pass the lint and all test scripts.

**Make sure you run** `lint:fix` **and** `test` **npm scripts before committing any code.**

## Testing

![testing-pyramid](https://user-images.githubusercontent.com/12231216/171414964-d43dd8d6-87ae-4691-8288-f5e752f65674.png)

