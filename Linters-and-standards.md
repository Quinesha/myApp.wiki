# What is a linter?
![image](https://github.com/Quinesha/myApp/assets/113134070/921ddd8d-2fe2-4738-ab4d-67a163acc0cb)
![image](https://github.com/Quinesha/myApp/assets/113134070/87649d3e-7916-4f1d-b654-094b038f91e6)
![image](https://github.com/Quinesha/myApp/assets/113134070/01ffcf85-fb95-4bcd-8c0b-412662530587)


A linter is a software tool that analyzes code to detect and report issues, errors, and stylistic inconsistencies. It helps ensure code quality and finds/fixes common programming mistakes. By using linters you can improve the readability and quality of your code. 

These are some key aspects and benefits of using a linter:

* **Error Detection**: A linter scans code for syntax errors, logic flaws, and  programming mistakes. It can identify issues like undefined variables, unused imports, incorrect function calls, and other errors that could lead to issues or unexpected behavior.

* **Code Style and Consistency**: Linters enforce style guidelines within your code. They check for formatting inconsistencies, indentation, line length, naming, and other style-related aspects. By maintaining a consistent code style, linters improve code readability and make collaboration easier, especially in team projects.

* **Automated Code Reviews**: Linters can perform automated code reviews by highlighting potential issues and suggesting improvements. They give feedback and suggestions to the user, improving the overall quality of the code.

* **Customizable Rules**: Linters can be customized through rule configurations. users can set specific rules, adjust severity levels, or define their own rules based on project requirements. This allows users to set specific guidelines tailored to their needs.

* **Integration with IDEs and Editors**: Linters integrate with popular integrated development environments (IDEs) and text editors, providing real-time feedback as you write code. They can display warnings, errors, or suggestions directly in the editor, allowing you to address issues when they occur.

* **Language Support**: Linters exist for various programming languages, including JavaScript, Python, CSS, and more. Each language may have its own linter tools with language-specific rules.

Some well-known linters include ESLint for JavaScript, Pylint for Python, Stylelint for CSS. These linters, along with many others, help developers write cleaner, more maintainable code by catching errors, enforcing coding standards, and promoting consistent coding practices.


# How do different linters compare to each other? 
| | ESlint | CSSLint  |  JSLint | TSLint  | SonarQube |
|---|---|---|---|---|---|
| Customizable  | yes | no  | no  |  no |yes|
| Releasedate | 2013  | 2011  | 2022  | 2012  |2006|
|  Installation | easy |  easy |  average | easy  |Complicated|
|Usability|easy|easy|average|N/A|relatively complicated|
|Popularity|popular|relatively popular|relatively popular|not popular anymore|not so popular|
|Up-to-date|yes|yes|yes|deprecated|yes|

# Which linter am I using?

For my linter I will be using ESLint. Some of the benefits of ESLint incude:

* **Code Quality**: ESLint helps maintain high code quality by detecting and highlighting potential errors, bugs, and problematic patterns in JavaScript code. It enforces best practices, coding conventions, and style guidelines, leading to cleaner more maintainable code.

* **Error Prevention**: ESLint catches errors and common programming mistakes. It identifies issues such as undefined variables, unused variables, semicolons, incorrect function usage, and more. By detecting these errors ESLint helps prevent bugs and improves code.

* **Consistent Code Style**: ESLint enforces coding style guidelines and ensures consistent formatting. It checks for indentation, line spacing, naming, and other style-related things. Consistent code style improves code readability, makes collaboration easier.

* **Customizability**: ESLint is very customizable. It has a wide range of configurable rules that can be enabled, disabled, or adjusted according to the specific requirements of the project. This flexibility allows you to define your own coding standards and tailor ESLint to their needs.

*  **Community and Ecosystem**: ESLint has a large and active community that continuously maintains and updates the tool. It has a large selection of plugins and extensions, providing additional rules and integrations for specific frameworks and libraries. The community and detailed documentation make it easier to use it than less well documented linters.

By using ESLint, I can improve my code quality, prevent errors, guarantee consistent coding practices. It promotes better code hygiene, and contributes to the quality of my project

# How am I using ESLint?

I mainly use ESLint to improve my code quality and ensure it stays consistent. For instance I have a habit of mixing using semicolons and not using semicolons. With ESLint I can make sure I stick to one. My current settings for ESLint are as follows:

``` 
{
    "env": {
        "browser": true,
        "es2021": true,
        "node": true,   
        "es6": true
    },
    "extends": "eslint:recommended",
    "overrides": [
    ],
    "parserOptions": {
        "ecmaVersion": "latest",
        "sourceType": "module"
    },
    "rules": {
        "indent": [
            "error",
            "tab"
        ],
        "linebreak-style": [
            "error",
            "windows"
        ],
        "quotes": [
            "error",
            "double"
        ],
        "semi": [
            "error",
            "never"
        ]
    }
}
```

As you can see I've set multiple rules including double quotes, tabs, no semicolons etc. Because of this I've noticed that my code is much more consistent.

## Sources
* https://eslint.org/blog/2022/08/new-config-system-part-1/
* https://yarnpkg.com/package/csslint
* https://palantir.github.io/tslint/usage/cli/
* https://docs.sonarqube.org/latest/setup-and-upgrade/install-the-server/
* https://stackshare.io/stackups/eslint-vs-jslint
* https://chat.openai.com/
* https://typescript-eslint.io/linting/troubleshooting/tslint/#:~:text=TSLint%20was%20a%20linter%20equivalent,should%20use%20typescript%2Deslint%20instead.
* https://github.com/SonarSource/sonarqube/releases