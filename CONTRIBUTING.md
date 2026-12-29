# Contributing

Bug reports, ideas and pull requests are welcome. For a larger change, please
[open an issue](https://github.com/nict41/pantry-ha/issues) first.

## Running the tests

The tests need the Python version named in the
[test workflow](.github/workflows/tests.yaml):

```bash
pip install -r requirements_test.txt
pytest
```

Every pull request runs them, along with the HACS and hassfest checks.

## Pull requests

1. Create a branch from `main`.
2. Add or update a test for any behaviour you change.
3. Update `README.md` if a sensor, event or option changes.

Changes to what the app sends must stay compatible with older versions of the
app, because the two are updated separately.

## License

By contributing you agree that your work is released under the
[MIT License](LICENSE).
