# Creating a strategy with the CLI tool

### Naming

When creating a strategy with the CLI tool, the strategy name _must_ be in [pascal case](https://en.wikipedia.org/wiki/Camel_case).

This is because the strategy name is used to create the strategy class name, which must be in pascal case. (it is also converted to snake case for the file name)

```bash
# create a new strategy
python manage.py create strategy MyNewStrategy

# results in an error
python manage.py create strategy my_new_strategy
```