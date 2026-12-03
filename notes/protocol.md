# Learning protocol

This protocol governs the HTML note ([html.md](html.md)) and the CSS note ([css.md](css.md)). The notes record what you learn from the study sites. They also measure your status against a baseline. The baseline is a proxy for the popular 80% of HTML and CSS.

## Baseline

### Table A: Core topics

- Source: the MDN "Learn web development" Core modules.
  - [Structuring content with HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
  - [CSS styling basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
  - [CSS layout](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout)
- A row is one article title from the module's main pathway. Test pages and challenge pages are practice, not topics, so the tables leave them out.
- Tier `Core`: an article on the main pathway. Tier `Additional`: an article that MDN lists under "Additional tutorials" and calls a stretch goal. Only tier `Core` counts in the score.
- Why a proxy: no source states an 80% cut. The Core pathway stands in for the 80%. The Additional tutorials stand in for the rest.

### Table B: popular elements (HTML only)

- Source: the [Web Almanac 2024, Markup chapter](https://almanac.httparchive.org/en/2024/markup), mobile data.
- A row is an element in the top 15 by share of element instances (Figure 2.14), by share of pages (Figure 2.15), or both.
- The Usage cell shows the exact value when the chapter gives one. When the chapter gives one range for a group of elements, the cell shows that range as a **band**. A band is not the element's own value. The protocol never fills a gap with a guess.
- Limits of this data:
  - `div` and the SVG element `path` inflate the instance counts.
  - The chapter shows only the top 15 per measure.
  - An element missing from table B is not necessarily unpopular.
- CSS has no table B. No CSS usage source is verified. The `css.md` table B stays empty until a source is read and verified. Adding it is a baseline change (see Freeze rule).

### Freeze rule

The topic list and the popular-element list stay fixed after the build. Change them only by an explicit decision. Write the date and the reason in the note. Reason: a moving baseline makes the score impossible to compare over time.

## Status levels

Set one status per row in table A and table B. Each level needs its evidence.

1. `Not seen`: no evidence.
2. `Seen`: you found the item in a site's source and can name it.
3. `Experimented`: you changed the item in DevTools. An entry in table C records the result.
4. `Rebuilt`: you wrote the item from a blank file without looking, and the result matches the original. The Evidence column links the file.

A status can go down. If you cannot redo a `Rebuilt` item, set it to `Seen`.

## Update after each lesson

1. Add one entry in table C for each element or property you met. Fill all five columns.
2. Set the status in table A. Set it in table B too, if the item is listed there. Use the status levels above.
3. Fill the Lesson and Evidence columns.
4. After the step-8 rebuild, set the rebuilt items to `Rebuilt`.
5. Recompute the Score table in each note.

## Score

- Score = rows at `Rebuilt` ÷ total rows.
- Count table A (tier `Core` only) and table B separately. Count HTML and CSS separately.
- The score is a proxy. It reads "Rebuilt share of the MDN Core topics" and "Rebuilt share of the popular elements". It does not prove that you know 80% of HTML or CSS.
- Priority list: the table B rows that are not yet at `Rebuilt`. Work on these first.
