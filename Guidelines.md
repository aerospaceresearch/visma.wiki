## A brief insight into the project

We have tried our best to create a well-documented code-base, you will find plenty of docstrings and comments which will guide your way if you try to get deeper in the code. However, it is difficult to be clear regarding all the logic used in the project just by looking at these docstrings. Thus here you will find text valuable for new developers. 

### Below are the general steps which occur when an expression is solved by VisMa: 
- ** The input string is entered by the user**: Inputted is accepted in the string format by VisMa.
- **Tokenization**: The input string is first cleaned by the `tokenizer.py` module. This means all the extra spaces are removed. Now the input string is split into various terms which are tokenized. The terms refer to objects of classes like Constant, Variable, Expression, Exponential, Trigonometric etc. Like a term sin(x) will be converted into a token of type Trigonometric, and a term "+" would be converted into a token of type Binary (or into `Plus()` which is a subclass of `Binary`) 
- **Doing the required operation**: After the expression is tokenized, the tokens are processed according to the operation asked by the user. While doing the operation project takes track of the steps (in the form of comments and animations) which is displayed later after the operation is done. "Comments and Animations" can be thought of as steps involved in solving an equation, where comments are English statements explaining a step and Animation is each mathematical step. 

That's how the project works in general.

## General Contributing Guidelines

We need and encourage new developers to contribute to the project. If interested in making any contributions to **visma** make sure to go through these steps:

- Clone/fork the dev branch of the repo.
- Before [building from source](https://github.com/aerospaceresearch/visma/wiki/Install#build-from-source) make sure to install all [dependencies](https://github.com/aerospaceresearch/visma/wiki/Dependencies).
- Make the necessary changes.
- Before making a PR or commit, run [all modules test](https://github.com/aerospaceresearch/visma/wiki/Tests).
- If all tests pass, make a PR or merge to the `dev` branch.

## Syntax guide

While making contributions to VisMa please be sure to follow these below mentioned points: 
- Follow **_camelCase_** for naming variables, functions etc. For example:
    - variables: _symTokens_, _axisRange_ etc
    - functions: _tokenizer_, _getLevelVariables_ etc
    - classes: _Function_, _SquareMatrix_ etc
- Use 4 spaces for tabs.
- For syntax test refer [this](https://github.com/aerospaceresearch/visma/wiki/Tests#syntax-tests).
