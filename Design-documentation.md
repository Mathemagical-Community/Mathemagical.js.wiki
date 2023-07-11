
# Design FAQ

This FAQ indicates the rationale for the current design decisions and related issues. Since the subject of this section is library design and development, rather than library usage, some familiarity with software design practices is assumed.

## Environment

<details>
<summary>
<b>Will Mathemagical provide a canvas object model, analogous to the Document Object Model (DOM)?</b>
</summary>
This may make sense, given Mathemagical's overall object-oriented approach. Currently, we have a limited version. In the long run, we may take inspiration from existing libraries such as Konva.js.
</details>

<details>
<summary>
<b>Why have separate classes for different types of coordinate systems?</b>
</summary>
Having separate classes for different types of coordinate systems seems consistent with <a href = "https://en.wikipedia.org/wiki/SOLID">SOLID development</a>. It also reduces the number of parameters that need to be passed in when creating the windows.
</details>