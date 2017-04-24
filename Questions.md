This wikipage discusses the question formatting. rforms stores questions in a .json file. An example of what this looks like can be found [here](https://gist.github.com/Jakeable/60ebdae1a8fe3918fee3be1f8efa9ee5). The basic schema is a list of dictionaries. 

Question types:

- `text` (a short-response field)
- `textarea` (a long-response field)
- `number` (a number field)
- `checkbox` (checkboxes)
- `dropdown` (dropdown)
- `radio` (radio buttons)

Validators:

- `min`: a minimum value/number of characters/number of options selected