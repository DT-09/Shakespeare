# The Merchant of Fibonacci

A small Shakespeare Programming Language (SPL) play that stages the Fibonacci sequence as a dialogue between characters.

## Source

- `the_merchant_of_fibonacci.spl` — the complete SPL play.

## What the play demonstrates

- A title, character declarations, acts, and scenes
- Character names as program variables
- Arithmetic expressions using character variables
- Input and output statements
- A scene transition used as a loop

## Run

Install an SPL interpreter that supports the syntax used by this source. One Python package implementation is distributed as `shakespearelang`; install it in a Python environment with:

```bash
python -m pip install shakespearelang
```

Interpreter distributions may expose different command-line entry points. Use the entry point documented by the installed implementation to execute `the_merchant_of_fibonacci.spl`.

## Notes

SPL is an esoteric, stack-based language whose programs are formatted as plays. The source follows the character, dialogue, stage-direction, arithmetic, input/output, and scene-control conventions shown in the SPL Fibonacci example by the Shakespearelang project.

The file has been committed as SPL source. It has **not** been run against an interpreter in this environment, so runtime behavior is not claimed as verified.
