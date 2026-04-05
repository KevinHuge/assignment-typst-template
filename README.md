# Assignment Typst Template

This project is a minimal Typst homework template.

## Files

- `template.typ`: reusable template definitions.
- `Assignment.typ`: blank starter file for a new assignment.
- `Assignment.pdf`: compiled output of `Assignment.typ`.

## Usage

### Local

Compile the example locally:

```bash
typst compile Assignment.typ
```

### Typst App

You can also use this template in the online editor at <https://typst.app/>.

1. Create a new Typst project.
2. Add `template.typ` to the project files.
3. Add a document file such as `Assignment.typ`.
4. Import the template with `#import "template.typ": *`.
5. Fill in your assignment content and export PDF from the web UI.

## Required Author Fields

Each author must provide:

- `name`
- `student_id`

Example:

```typst
authors: (
  (
    name: "Alice Zhang",
    student_id: "12345678",
  ),
)
```

## Optional Fields

At the project level:

- `abstract`
- `keywords`
- `lang`
- `region`

At the author level:

- `organization`
- `email`

## Minimal Example

```typst
#import "template.typ": *

#show: project.with(
  title: "Homework 1",
  authors: (
    (
      name: "Alice Zhang",
      student_id: "12345678",
    ),
  ),
)

#problem[
  Problem content.
]

#solution[
  Solution content.
]
```
