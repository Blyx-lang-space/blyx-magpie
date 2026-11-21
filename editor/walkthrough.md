## Integrate unevenly spaced observations

Returns [area, span-weighted mean, widest gap, exceeds gap limit]. Rejects duplicate or reversed sample times. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `magpie-demo.blyx`.
2. Type `blyx-magpie-demo` and select **Magpie — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
8
2
3
1
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-magpie)
