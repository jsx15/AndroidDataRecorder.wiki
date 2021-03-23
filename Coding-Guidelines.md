# Workflow

The master branch only holds working versions of the project. The develop branch is the branch we will be working on. When implementing a new feature you start with a feature branch based on the develop branch.

The name of the feature branch will be feature/name-of-the-issue-in-kebab-case. If you work on an issue named "Project Base" the name of the branch would look like that: feature/project-base. If the issue is finished, your feature branch will be merged into the develop branch.

# Docstrings

Every docstring should contain a general description of the function, a description of the parameters and a description of the return value.

```
/// <summary>
/// Connect to a Android device over a Network
/// </summary>
/// <param name="param1"> Description </param>
/// <param name="param2"> Description </param>
/// <returns> param1 + param2 </returns>
public int add(int param1, int param2) {
    return param1 + param2;
}
```
# Naming of branches

The main branch only holds working versions of the project. When implementing a new feature or fixing a bug you start with a branch based on the main branch.

The name of the branch should match the following pattern:

    <type>/<issue-name-in-kebab-case>

- type: feature or bug

- name: a short version of the name of the feature/bug that you are working on

# Commits

The message of the commit should match the following pattern:

    [ADR-<issue-number>] Message

    Body


Message: a short description of the changes

Body: an optional longer description

# Line Length
If a function call exceeds the maximum line length, for example:
```
int sum = Math.sum(param1, param2, param3, param4, param5, param6, ...);
```
you should add some linebreaks to make it look like the following:
```
int sum = Math.sum(
    param1,
    param2,
    param3,
    param4,
    param5,
    param6,
    ...
);
```