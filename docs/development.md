[Back to the README](../README.md)

# Development

The tests build pretend game screens from the button pictures in `img/` and a pretend mouse, so they run
anywhere, without the game or a screen:

```bash
pip install -r requirements-dev.txt
python -m pytest
ruff check .
```

The README pictures are drawn from the routine. After changing `routine.py` or `config.py`, run
`python docs/images/src/export_routine.py` (a test fails until you do), then render the HTML files in
[`docs/images/src/`](images/src/) again as described at the top of each one.
