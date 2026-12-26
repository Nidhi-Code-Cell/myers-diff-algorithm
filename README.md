# Myers Diff Java

A Java implementation of the Myers diff algorithm, supporting line-by-line diffing and character-level highlighting.

## Project Structure

- `src/Main.java`: Command-line interface and main entry point for running diffs.
- `src/MyersDiff.java`: Core implementation of the Myers diff algorithm.

## How to Build and Run

Compile the Java files:

```bash
javac src/Main.java src/MyersDiff.java
```

Run the program using `java` from the root directory:

```bash
java src.Main lines <fileA> <fileB>
java src.Main highlight <fileA> <fileB>
```

## License

This project is provided as-is under the MIT License.