# Feature Showcase

This page demonstrates a few Material for MkDocs features that make docs more useful.

## Content tabs

=== "Python"

    ```py title="hello.py" linenums="1"
    def main():
        print("Hello from MkDocs Material")

    if __name__ == "__main__":
        main()
    ```

=== "JavaScript"

    ```js title="hello.js" linenums="1"
    function main() {
      console.log("Hello from MkDocs Material");
    }

    main();
    ```

## Admonitions

!!! info "Helpful callout"

    Admonitions are perfect for tips, warnings, requirements, and notes.

??? question "Can this section collapse?"

    Yes. Use `???` instead of `!!!` to make it collapsible.

## Mermaid diagrams

```mermaid
graph LR
  A[Write Markdown] --> B[Preview Locally]
  B --> C[Push to GitHub]
  C --> D[Publish on GitHub Pages]
```

## Emoji and icons

You can add visual cues quickly with emoji support: :rocket: :memo: :sparkles:
