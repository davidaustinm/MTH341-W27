# Notes on the MTH 331 daily preps and in-class activities

These notes come from converting the Winter 2026 MTH 331 materials to PreTeXt:

- the 23 daily preps (`latex/daily-prep/331.DP.*.tex`);
- the SMSG axiom handout;
- the 25 in-class activities (`latex/activities/*.tex`);
- the Math 495 Euler-line activity.

Typos and small wording fixes have already been made in the PreTeXt versions, so they aren't listed here. What follows are things worth knowing about the originals: numbers that don't agree across handouts, statements whose mathematics didn't match the figure or the construction, and missing or misnamed files.

Dates below identify the handout, for example "activity 2.10" or "DP 3.24".

## 1. Theorem and definition numbers that disagree across handouts

I didn't change these in the conversion, because the right fix depends on the numbering in the course textbook.

| Label | One use | Another use |
|---|---|---|
| Theorem N10 | AAS in activity 2.03, activity 2.05 and DP 3.26 | CITT in activity 2.10 |
| Theorem N11 | CITT in activities 2.03 and 2.05 | AAS in DPs 2.05 and 2.10 |
| Theorem N19 | HL in activity 2.10 and DP 3.26 | AIAT in activity 2.12 |
| Theorem N20 | AIAT in activities 2.17, 2.19 and 3.17 | "perpendicular to the same line ⇒ parallel" in activity 2.12 |
| Theorem N23 | "at least one parallel through P" in activity 2.12 | the same result is N24 in activities 2.17, 2.19 and 2.26 |
| Def 21 | Saccheri quadrilateral in activities 2.19 and 3.17 | distance from a point to a line in activities 2.24 and 2.26 |
| Def 35 | diameter in DP 3.31 and activity 3.31 | inscribed angle in DP 4.02 |

Some related points:

- **Activity 2.12** appears to number one lower than the later activities from AIAT onward. It has AIAT as N19 and N20–N23 as its four new results. Activities 2.17 onward have AIAT as N20 and the parallel-existence result as N24.
- **Activity 2.19** lists the parallel-existence result as Theorem N24 in its reminders. A few paragraphs later it refers to the same result as "neutral Theorem N23".
- **AAS and CITT** trade places: the activities from 2.03 and 2.05 and DP 3.26 have AAS as N10 and CITT as N11. But DPs 2.05 and 2.10 call AAS N11, and activity 2.10 calls CITT N10.

## 2. The theorem list uses older numbering

The theorem list in `latex/activities/00 - theorem list W14.pdf` (now the Theorem List page in the PreTeXt Course Notes) is from Winter 2014. Its numbers don't match the 2026 handouts and activities, so students who use both will see different numbers for the same theorem. Some examples:

| Result | 2014 list | 2026 handouts |
|---|---|---|
| Vertical Angle Theorem | N4 | N3 |
| Isosceles Triangle Theorem | N7 | N6 |
| Exterior Angle Theorem | N9 | N8 |
| Uniqueness of the perpendicular | N10 | (not numbered this way) |
| ASA | N11 | N9 |
| AAS | N12 | N10 (N11 in two DPs) |
| Hypotenuse-Leg | N20 | N19 |
| AIAT | N22 | N19 or N20 |
| Saccheri-Legendre | N29 | N31 |
| Concurrency of Angle Bisectors | N34 | N33 |
| CAIAT | E2 | E3 |
| Euclidean Triangle Angle Sum | E3 | E4 |
| Parallelograms | E7 | E7 |
| Rhombi | E8 | E26 |
| Rectangles | E10 | E28 |
| Squares | E11 | E42 |
| Three Parallels | E12 | E8 |
| Midpoint Triangle Theorem | E14 | E10 |
| Concurrency of Perpendicular Bisectors | E15 | E13 |
| Concurrency of Medians | E17 | E14 |
| Basic Proportionality Theorem (I and II) | E22, E23 | E19, E20 |
| AAA, SAS, SSS Similarity | E25, E26, E27 | E23, E24, E25 |
| Concurrency of Altitudes | E21 | E38 |
| Euler line | E34 | E39 |
| Nine Point Circle | E35 | E44 |
| Pythagorean Theorem | E36 | E45 |

The 2014 list also has the separate EE1–EE9 series of equivalents of the Euclidean parallel postulate, which the 2026 handouts don't use, and it states the Euler line as S-M-H where the 2026 activity states H-M-S (the same order read the other way). An updated list in the 2026 numbering would be the natural replacement; the PreTeXt page can be renumbered once the textbook numbering is settled.

## 3. Statements that didn't match the figure or the construction

I corrected each of these in the PreTeXt version. Please check that the correction is what you intended.

- **DP 1.27.** The angle bisector of ∠ABC was said to meet "side BC". It meets the opposite side, AC. The conversion says AC.
- **DP 2.03 (ASA, Question 2).** The text says AC > DF, and that X on AC has AX ≅ DF. In the figure, DF is about as long as AC, so it doesn't show this case. The PreFigure version draws DF shorter, matching AX.
- **DP 3.03.** The quadrilateral was described as having AB ∥ CD and **AD ∥ BD**. AD and BD share the point D, so this should be AD ∥ BC.
- **DP 3.24.** The line through D (on AB) was to be constructed "parallel to AB". A line through a point of AB can't be parallel to AB. The intended line, as in the figures and in Theorems E19 and E20, is parallel to **AC**.
- **Activity 3.26.** The agenda says "For Thursday, 3/26", which is that day's own date. The closing line says "For Tuesday 3/31", so I changed the agenda to match.
- **Activity 4.02.** The text says "suppose we have a circle with center O and diameter AC, as pictured below". The relevant figure (`central-angle-circle-2`) is above that sentence, and nothing below matches it.
- **Activity 4.07, Euler line, Step 1.**
  - Step 1 constructs the altitude, median and perpendicular bisector from **B** to AC, and the figure (`euler-line-1`) shows the altitude from B.
  - The next sentence then defines P as the point where SM meets "the altitude from **A**".
  - I changed this to "from B". Step 2 correctly uses the altitude from A.
- **Activity 4.09, Theorem E43\*** (in the reference list). It says "one pair of adjacent angles", leaving out "congruent". The full statement of E43 later in the handout includes "congruent", so I added it.

## 4. Statements that differ between two versions

- **Activity 4.09, Theorem E40 (kites)** is stated two ways in the same handout:
  - In "Key results from today's DP", a quadrilateral has two pairs of adjacent congruent sides **iff one of its diagonals perpendicularly bisects the other**.
  - In the reference list, it holds **iff its diagonals are perpendicular**.

  These aren't equivalent. A quadrilateral with perpendicular diagonals need not be a kite, so the first version looks correct. I left both as written.
- **Activity 2.10, Theorem N17 (Hinge).** The conclusion compared the third side of the first triangle with "the third triangle in the second triangle". It should say the third *side*. I fixed this; it's mentioned only because it's in a theorem statement.

## 5. Figures whose labels don't match the text

The PreFigure versions follow the text. The original images differ:

- **`CAIAT.jpg`** (activity 2.26) labels the transversal *h*. Theorem E3, printed next to it, calls the transversal *t*.
- **`non-cyclic-quadilateral.jpg`** (activity 4.02) labels the circle's center *O*. The text says "Call the center of this particular circle *S*."
- **The Math 495 Euler-line activity** calls the orthocenter, centroid and circumcenter *E*, *F* and *H*. One question then asks "how large *PS* can be", which uses neither those names nor the H, M, S of the 331 materials. Both naming schemes may need updating if this activity is reused in 331.

## 6. Missing or misnamed files

- **The Euler-line activity** (`495.1.28.19 - Euler line.tex`) uses `GGB-E-L.png`, `GGB-E-L-2.png` and `GGB-E-L-3.png`. These aren't anywhere in the source folders. The PreTeXt version has a note in place of each.
- **Activity 3.17** includes `images/Saccheri.jpg`, but the file is `images/saccheri.jpg`. This compiles on a Mac, whose filesystem ignores case, but fails on Linux and on most build servers.
- **`hinge.jpg`** exists in both `latex/activities/images/` and `latex/daily-prep/images/`, but they are different pictures:
  - In the activities, it's a pair of triangles ABC and DEF.
  - In the daily prep, it's a single triangle.

  Both are fine where they're used, but sharing one name invites mix-ups.
- **`circle-diameter` and `area-acute`** are included without an extension in activities 3.31 and 3.19. This works with pdfLaTeX, but it's inconsistent with the other includes.

## 7. References that depend on the printed page

These made sense in the printed packet but not online. I reworded them in the PreTeXt version, and you may want to do the same in the LaTeX if the packet is ever reorganized:

- Activity 4.09: "especially on p. 95". The page number comes from `\setcounter{page}`, so it changes whenever the packet is reordered.
- Activity 4.14: "State your reasoning in the space to the right of the figure above" and "the natural question … that we raised on the bottom of the previous page".
- Activity 4.14: "On the left figure … On the right figure", for two copies of the same image.
- DP 4.16: "Using the triangle on this page".

## 8. Leftover material in the LaTeX files

- Activities 1.13 and 1.15 each contain about 90 lines after `\end{document}`, from an older version of the course. This includes the "Five important things" list, a Geogebra introduction and an older AI policy. They don't print, but might be worth removing or moving elsewhere.
- Activity 1.13 has long commented-out quotations (Ward et al. 2017, Kosmyna, Anderson) that you may have meant to include.
