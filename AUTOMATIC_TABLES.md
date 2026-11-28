# Automatic table updates from the data repository

Website tables are rebuilt directly from the GAP data files in the same repository:

`https://github.com/designs-groups/designs-groups.github.io`

The builder is:

`scripts/update_data_tables.py`

The folder-to-page mapping is:

`data/table_sources.json`

## Automatic changes

When a `.g` file is added, changed, renamed, or removed, the build regenerates
the affected table rows:

- numerical counts are parsed from the file's Number of designs section;
- the raw-file URL and Download `.g` button are regenerated;
- the Remark line supplies the Comments field;
- old rows disappear when their source files disappear;
- new rows appear when new files are added to configured family folders;
- stable bibliography associations in `data-refkeys` are preserved while a
  file keeps the same repository path.

## Automatic updates in the same repository

The website and GAP data files now live in the same repository. A push to the
`main` branch automatically rebuilds the database tables and deploys the site.

No cross-repository dispatch token is required.

An hourly synchronization remains configured as a fallback.

## New files

New files under configured family folders are added automatically. For example:

`Flag-transitive/Alternating groups/A6.g`

goes to the Flag-transitive Alternating groups page.

The existing legacy file:

`Block-transitive/A5.g`

is explicitly mapped in `data/table_sources.json`.

For any additional root-level legacy file, either move it into its family folder
or add a `file_page_overrides` mapping.


## Group and list-name columns

For each `.g` file, the first table column `G` is read from the header line

```text
Group (autSubgroup): G = ...
```

using the text after `Group (autSubgroup):` and before the first `=`. If no `=`
is present, the full value after the colon is used.

The second column, `Name`, records the GAP list variable named in the
Remark/header block, for example `lD_A5`. The parser accepts a description such
as `lD_A5 is the list of the designs`, accepts the same information directly on
the `Remark:` line, and falls back to the first assignment `lD_name := ...`.

## Table ordering

Every rebuilt table is sorted in natural alphabetical order by the displayed
group name, for example:

```text
A5
A5.2
A6
A6.2_1
A6.2_2
```

Adding, removing, renaming, or updating files causes the affected tables to be
regenerated and resorted automatically.


## References from the GAP data files

Each `.g` file may contain one or more comment lines of the form:

```text
# References: CL15, ADa
```

The keys are BibTeX keys from `bibliography/references.bib`. During the site build:

1. `update_data_tables.py` reads the `References:` line and stores the keys in the row;
2. `build_bibliography.py` converts those stable keys to the current numbered bibliography links;
3. bibliography renumbering therefore does not require changes to the `.g` files.

An empty line such as `# References:` leaves the References cell empty until sources are assigned.

If a valid BibTeX key appears in a `.g` file but is not yet listed in
`bibliography/keys.txt`, the bibliography build automatically includes that
entry in the published bibliography. An unknown key causes the build to stop
with a clear error rather than publishing a broken reference.



## Scope of references

The website states that references are not intended to be exhaustive. A reference associated with a data row does not necessarily identify the first publication in which the corresponding design was constructed.


## Fully automatic reference preparation

On every build, before table generation:

1. `.g` files missing a References header receive a blank `# References:` line.
2. BibTeX entry keys are normalized from standard `alpha.bst` labels.
3. Book keys receive `-BOOK`; handbook keys receive `-HANDBOOK` instead.
4. Historical aliases in `bibliography/key-map.json` are resolved.
5. Matching keys in `.g` `References:` lines are migrated automatically.
6. Database tables are generated from the updated build workspace.
7. The published Bibliography is rendered with `abbrv.bst`, and numbered table
   links are regenerated.

These transformations occur in the GitHub Actions build workspace. They are used
for the deployed website but are not committed back to the repository.


## Transitive groups tables

The Flag-transitive and Block-transitive `Transitive groups` tables use `v`
(number of points) in the first column instead of the group name `G`.

For those files, the builder reads `v` from the current repository header and filename formats as well as other common forms such as:

```text
# Tranitive groups on 2 points
# Transitive groups on 15 points
# v: 15
v := 15;
# Number of points: 15
# Degree: 15
```

The repository filename format `v_02.g`, `v_03.g`, and so on is supported directly. Numeric forms such as `15.g`, `v15.g`, and `v-15.g` are also accepted.
Rows in these two tables are sorted numerically by `v`. Other database tables
continue to use `G` in the first column and natural alphabetical ordering.


## Comments column

The Comments column is generated from the remarks section in each `.g` file.
Both `Remark:` and `Remarks:` are accepted. If the heading is followed by
multiple lines, only the first non-empty remark line is placed in the table.


## Flag-transitive column

For every table in the Flag-transitive database, the `Flag-transitive` column
is set automatically equal to the `Total` number of designs. This is enforced
by the table builder for every future rebuild.


## Zero counts

Numerical property columns use `0` when no design in the corresponding data
file has that property. An em dash is not used for design counts. This applies
to Point-primitive, Point-imprimitive, Block-primitive, Block-imprimitive,
Flag-transitive, and Anti-flag-transitive counts.


## Opening data files

Clicking anywhere on a database table row opens the corresponding raw `.g`
file in a new browser tab. The direct link in the first column also opens in
a new tab. The Download `.g` button continues to download the file.


## Group ordering

Non-transitive database tables use a group-notation-aware sort order. A base
group is listed before its colon extensions. Indexed variants such as `2_1`,
`2_2` are ordered by index, power variants such as `2^2` follow the indexed
variants, and longer extension chains follow their prefix.

For example:

```text
L3(4)
L3(4):2_1
L3(4):2_2
L3(4):2^2
L3(4):3
L3(4):3:2_1
L3(4):3:2_2
L3(4):S3
L3(4):D12
```

Transitive-group tables continue to be sorted numerically by `v`.


## Visit counter

All pages display the shared site-wide Visits counter directly below the
Updated line in the normal footer text flow. It is not placed in a separate
right-side footer box.

## Data-access counting

The site-wide Visits counter also receives a hit whenever a user accesses a
data file through any of these routes:

- clicking anywhere on a database row;
- clicking the direct group or `v` link in the first column;
- clicking the Download `.g` button;
- activating a row from the keyboard.

These access events use the same site-wide counter as ordinary page loads.


## Native right-click menu on database tables

The body cells of every database row use genuine HTML links. Right-clicking
inside a data cell therefore opens the browser's native link context menu,
with options such as Open Link in New Tab, Open Link in New Window, and Copy
Link. Table headings are not links.

The Download `.g` control is also a genuine link, while its normal left-click
behavior still downloads the file. Empty References cells link to the raw data
file; populated References cells keep their bibliography links and open them
in a new tab.


## Catalogue landing pages

The Flag-transitive and Block-transitive landing pages list the groups or
degrees available under each group class. The group or degree link opens the
raw `.g` data file. The Number of designs and Information links jump to the
corresponding anchored row in the detailed table page.

The catalogue is rebuilt automatically after the database tables are rebuilt.


## Atlas-style landing pages and extra flag columns

The Flag-transitive and Block-transitive landing pages use an Atlas-style
inline list under each group class rather than a table. A remark box explains
that group or degree names open raw `.g` data files, while the class heading
and "Enumeration information" open the detailed table.

The table builder adds `Flag-regular` to Flag-transitive database tables and
`Flag-semiregular` to Block-transitive database tables. Missing counts are
displayed as `0`.



## Borderless catalogue grids and exceptional group notation

The Flag-transitive and Block-transitive landing pages use the same `notice`
box style as the detailed table pages, followed by an Atlas-style borderless
12-column grid of available groups or degrees under each group class.

Group and degree names in the grid open the corresponding raw `.g` file.
The class heading and "Enumeration information (number of designs with certain
symmetries)" open the detailed table for that class.

Group-name rendering handles common exceptional notation, including `G2(3)` as
`G_2(3)` and twisted notation such as `^2B2(8)` or `^2B_2(8)` as
`{}^2B_2(8)`.



## Group sorting and 14-column catalogue grids

Group sorting is automatic and uses a top-level extension parser. Base groups
are ordered before their extensions, for example `G2(3)` before `G2(3):3`.
The previous `L3(4)` extension ordering is preserved.

The catalogue landing pages use full-width, borderless, 14-column group grids.
The catalogue notice is formatted as three lines.



## Degree grids and sidebar links

The Flag-transitive sidebar heading links back to the Flag-transitive landing
page on the Flag-transitive branch pages.

Transitive detailed table pages display `Degree` instead of `v`, and degree
values are rendered as LaTeX and not bold. Primitive detailed table pages also
use `Degree` as the first column heading.

On the landing pages, the Transitive groups section title is displayed as
`Transitive groups (of degrees)` only in the page content, not in the sidebar.
Transitive and Primitive catalogue grids use 20 full-width columns; all other
catalogue grids use 12 full-width, borderless, left-aligned columns.



## Sidebar heading links and singular degree wording

The Flag-transitive and Block-transitive sidebar headings link back to their
respective main landing pages, and their linked text is forced to remain white.

The page-content headings use the singular wording `Transitive groups (of degree)`
and `Primitive groups (of degree)`. Sidebar labels remain unchanged.



## Sidebar heading link correction

The Block-transitive sidebar heading is linked back to the Block-transitive
landing page on every Block-transitive branch page, including Alternating
groups. The Flag-transitive sidebar heading is also checked in the same way.



## Exceptional group notation fixes

The group-name renderer repairs common compact exceptional labels in raw data
or filenames. In particular, `2B2(8)` and `^2B_2(8)` render as
`${}^{2}B_{2}(8)$`, `G23` or `G2(3)` renders as `$G_{2}(3)$`, and
`3D4(2)` or `^3D_4(2)` renders as `${}^{3}D_{4}(2)$`.



## Bold catalogue class titles

On the Flag-transitive and Block-transitive main catalogue pages, only the
group-class titles such as Alternating groups, Classical groups, and Sporadic
groups are displayed in bold. Group entries and sidebar labels are unchanged.



## Group-order and notation recheck

The group sorting and rendering were rechecked. Indexed extensions such as
`2_1` and `2_2` are preserved in display, while compact exceptional names are
canonicalized for sorting and rendering. In particular, `G23` sorts and renders
as `G2(3)`, `2B2(8)` as `{}^2B_2(8)`, and `3D4(2)` as `{}^3D_4(2)`.



## Aligned catalogue action columns

On the Flag-transitive and Block-transitive main catalogue pages, the class
title, `Enumeration information (number of designs with certain symmetries)`, and
`Number of designs` text are aligned in fixed columns. On narrower screens the
layout falls back to a single left-aligned column.



## G-based flag-property columns

The columns `Flag-regular`, `Flag-semiregular`, and
`Anti-flag-transitive` are read from explicit lines in each `.g` file and are
interpreted for the constructing group `G` (`BDautSubgroup(D)`), not for the
full automorphism group `Aut(D)`. Accepted metadata includes forms such as
`Flag-regular true`, `Flag-semiregular: [ true, false, true ]`,
`Anti-flag-transitive: [ 1, 4, 7 ]`, or GAP-style assignments such as
`antiFlagTransitive := 2;`.

Three-number summary rows such as `Anti-flag-transitive 0 0 7` are ignored for
these G-based columns.



## Catalogue header-line cleanup

On the Flag-transitive and Block-transitive main catalogue pages, the line above
each group-class section is removed. A single full-width line is placed below
the class/action row instead. Underlines are removed from the class-title and
`Enumeration information` links in that row.



## Single catalogue separator line

On the Flag-transitive and Block-transitive main catalogue pages, conflicting
separator rules are overridden so that each group-class header has exactly one
full-width line below the class/action row and no extra line above it.



## Enumeration-information wording everywhere

The catalogue action-link wording has been updated throughout the package to
`Enumeration information (number of designs with certain symmetries)`. This
change applies to static pages, automatic catalogue-generation scripts, and
documentation.


## Missing property counts and conditional data

When a `.g` file contains no explicit count, true/false value, or list for an
enumeration-property column, the associated table cell displays `—`. This means
that the number of designs with that property has not been computed or is not
available from the data file.

The first line of the `Remark:` or `Remarks:` section is written in the Comments
column. If that line does not state that all designs are included, or that no
designs exist, the row is treated as conditional. The main catalogue pages mark
such groups by a red `*`, meaning that the designs for the group are obtained
under some conditions.



## Catalogue notice bold wording

On the Flag-transitive and Block-transitive main catalogue pages, the notice box
uses bold wording for `group or degree` in the first line. The old wording
`class heading` is changed to the bold phrase `group type heading`.



## Author portraits and red conditional marker

The conditional-data marker is a red `*`, displayed slightly larger than the
surrounding text. The author portraits are placed to the right of each author
information block. Portrait canvases are matched in size and use the same
background colour as the author boxes; faces are not altered.



## Clean author portrait placement

The author portraits use the original images again, with no face processing or
background replacement. Seyed Hassan Alavi's portrait is mirrored across the
vertical axis. Both portraits are positioned in the blank right-side area of
their author boxes and vertically centred, rather than below the address.



## Restricted-condition wording and right-side portraits

The restricted-condition sentence is now:
`The designs for the groups indicated by * are obtained under some restricted
conditions.` The visible star is red and larger.

The author portraits use a fixed right-side blank area beside the address text.
Seyed Hassan Alavi's portrait is mirrored and its white background is matched to
the author-box colour without face alteration. Ashraf Daneshkhah's original PNG
is composited onto the same author-box background colour without face alteration.

- Version 18: both author portraits are ovally cropped while preserving the current right-side layout.

- Version 19: moved Seyed Hassan Alavi's portrait slightly higher, with no other changes.

- Version 20: made Ashraf Daneshkhah's oval portrait crop slightly smaller, with no other changes.

- Version 21: fixed the page header so the title is only `Designs by Groups`; the dash and restricted-condition explanations stay in the notice boxes.

- Version 22: optimized image weight by using WebP for the displayed author portraits and removing unused image source files, with no visual/content changes to the site.

- Version 23: changed only the footer subtitle to `Constructions and classifications of combinatorial block designs.`

- Version 26: replaced visible `Imprimitive groups` catalogue links/pages with `Parameter sets`; parameter-set pages are rebuilt automatically from GAP data files using `scripts/update_parameter_sets.py`.

- Version 27: reordered the final symmetry columns in associated database tables to Flag-transitive, Anti-flag-transitive, then Flag-regular or Flag-semiregular.

- Version 28: refined Parameter sets pages/landing sections: narrowed the Number of designs column, deduplicated repeated group labels, changed the landing-section link text, and kept automatic data generation from repository GAP files.

- Version 29: removed `ft` and `bt` from the public Parameter sets enumeration-information wording.

- Version 30: removed bold styling from the `Click to access the data` link in the Parameter sets section; automatic parameter-set updating remains unchanged.

- Version 31: added a notice to Transitive and Primitive group pages that the listed `.g` files are separate data files and that designs within each file are sorted by parameters.

- Version 32: changed Parameter sets generation to collect only from group-type folders, excluding Transitive groups and Primitive groups folders.

- Version 33: added search-engine support with `docs/robots.txt`, `docs/sitemap.xml`, canonical links, meta descriptions, and an automatic `scripts/update_seo.py` workflow step.

- Version 34: added a separate sidebar `Useful links` box below `Report an error`, with local lightweight GAP and ATLAS logo badges and links.

- Version 35: moved GAP and ATLAS useful links into the sidebar list below Licence and removed the separate Useful links box.

- Version 36: replaced logo/card useful links with simple GAP and ATLAS text links below Licence in the sidebar.

- Version 37: arranged the sidebar into three boxes: main navigation through Licence, Useful links with simple GAP/ATLAS text links, and Report an error.

- Version 38: adjusted the separate Useful links sidebar box so GAP and ATLAS rows use the same full-width dimensions as the main sidebar list rows such as Licence.

- Version 39: reordered Useful links so ATLAS appears before GAP.

- Version 40: fixed the GitHub Actions workflow to run `scripts/update_parameter_sets.py`; parameter-set generation now explicitly scans only Alternating, Classical, Exceptional, and Sporadic group folders and excludes Transitive and Primitive folders.

- Version 41: made the separate Useful links sidebar box and its dark-blue title bar exactly full-width, matching the main sidebar box containing Licence.

- Version 42: made the Useful links title a standard full-width sidebar row matching Licence, and preserved the parameter-set workflow/generator fix.

- Version 43: restored Useful links as a separate box with a full-width dark heading matching Licence, and made the parameter-set generator explicitly exclude both Transitive groups and Primitive groups folders.

- Version 44: rewrote parameter-set generation to collect data directly and only from `.g` files in the four group-type folders: Alternating groups, Classical groups, Exceptional groups, and Sporadic groups.

- Version 45: made `update_catalogue_indexes.py` run `update_parameter_sets.py` before rebuilding catalogue landing pages, so Parameter sets are generated even if the older workflow omits the separate parameter-set step. Parameter data are collected only from `.g` files in Alternating, Classical, Exceptional, and Sporadic group folders.

- Version 46: narrowed the parameter columns in Parameter sets tables and clarified that Number of designs counts designs obtained from the groups in the Group column, not all designs with that parameter set.

- Version 47: added Affine groups pages for flag-transitive and block-transitive designs, configured automatic table generation from `.g` files in Affine groups folders, and included Affine groups in Parameter sets generation.

- Version 48: moved Affine groups after Primitive groups in sidebars and on the flag-transitive/block-transitive catalogue pages.

- Version 49: added automatic sidebar navigation rebuilding from `data/table_sources.json`; verified that Primitive groups and Affine groups pages are populated from their `.g` folders, with Affine groups ordered after Primitive groups.

- Version 50: on main catalogue pages, Affine groups are displayed by degree, while Affine detailed tables and Parameter sets Group entries use the actual group label from the `.g` file.

- Version 51: made Affine groups use the same degree-grid style as Transitive groups and Primitive groups on the main catalogue pages, while keeping the detailed Affine tables indexed by group G.

- Version 52: made the detailed Affine groups pages match the Transitive/Primitive degree-page style: title with `(of degree)`, first column Degree, and degree row labels; Parameter sets still use actual group labels.

- Version 53: removed underlines from degree-number links on catalogue degree grids and detailed degree pages.

- Version 54: Parameter sets now read actual G labels from the Non-isomorphic designs summary table inside Affine `.g` files, instead of using degree filenames such as `v_05`; underline removal for block-transitive degree/table-number links was strengthened.

- Version 56: based on version 54; the Parameter sets pages now use `parameters.html` URLs, and all internal website, script, sitemap, canonical, and workflow references were updated.

- Version 57: Parameter sets now extract actual group names from the `G` column of the `Non-isomorphic designs` table in Affine `.g` files for both flag-transitive and block-transitive data; Affine degree filenames such as `v_09` are no longer displayed as group names.

- Version 58: updated the sorted-by-parameters notice, changed Γ/Σ to Γ/Σ, and expanded Parameter sets pages to include Number of designs columns: Total, Point-primitive, Point-imprimitive, Block-primitive, and Block-imprimitive.

- Version 59: fixed Parameter sets table widths/count-column styling, added three-state sorting, kept Group cells left aligned, rendered Γ/Σ as Γ/Σ in pages, and changed Parameter sets counts to use the All designs table in the associated `.g` files when present.

- Version 60: Parameter sets count columns now read the Total column from the `number of non-isomorphic designs` summary table: Total, Point-primitive, Point-imprimitive, Block-primitive, and Block-imprimitive. Summary counts are used only when the file has a single parameter set; otherwise row-level data prevent assigning counts to the wrong parameter.

- Version 61: fixed Parameter sets table styling: parameter columns are narrow again, Number of designs columns use regular count-column styling, and the Group column is left-aligned. Also removed remaining Γ/Σ words from generated/static text.

- Version 62: all Parameter sets data generation, final column widths, Group-column left alignment, three-state sorting support, notice correction, and Γ/Σ replacement are automatic in scripts and GitHub Actions. No manual HTML editing is required after a `.g` file is added or changed.

- Version 63: one automatic pipeline (`scripts/update_site.py`) rebuilds all detailed tables from their associated `.g` folders, Parameter sets, catalogue pages, navigation, bibliography, footer and SEO, applies final text/symbol formatting, and runs `scripts/validate_site.py` before deployment.

- Version 64: Parameter sets now use the exact Alternating-groups count headings and measured column widths, keep the five parameter columns at 58 px, force the Group heading and entries left, and retain automatic `.g`-driven rebuilding through `scripts/update_site.py`.

## Version 102: Miscellaneous groups (visible) and Affine groups (retained)

On both Flag-transitive and Block-transitive landing pages, the visible
**Affine groups** catalogue section is replaced by **Miscellaneous groups**.
The sidebar likewise lists Miscellaneous groups in that position. The new
`miscellaneous.html` pages follow the same layout, notice and enumeration table
as the Alternating groups pages and will automatically read `.g` files added
to `Flag-transitive/Miscellaneous groups/` and
`Block-transitive/Miscellaneous groups/`.

The existing `affine.html` pages and the `Affine groups/` source-folder
mappings are deliberately retained. They remain accessible by direct URL and
continue to contribute to their own data-table builds. Later releases exclude
Affine groups from both Search the database (version 111) and Parameter sets
(version 116). The `hidden_catalogue_folders` setting in
`data/table_sources.json` affects only visible landing-page categories and
sidebars, not data ingestion; each index separately controls its eligible sources.


## Projects folders (Flag-transitive and Block-transitive)

Project data files are read automatically from the **case-sensitive** GitHub
repository folders `Flag-transitive/Projects/` and `Block-transitive/Projects/`.
Each `.g` file must have a `# Project: ...` header and a standard
`# 1. Number of designs:` enumeration. The Project header supplies the
**Project Description**; the enumeration populates the ten numerical columns.

The two Projects pages are rebuilt by the **same** GitHub Actions pipeline as
the group-family pages. Adding, replacing, renaming or removing a `.g` file
on `main` automatically updates the Projects table, the Projects total on the
respective main catalogue page, and any applicable Search/Parameter sets data.
The raw-file links retain the exact `Projects/` path and open in a new tab;
Download `.g` uses the same mechanism as the group-family pages.

The website archive may contain empty `Projects/` folders with `.gitkeep`;
these are placeholders, not copies of the private or historical GAP files.
Do not replace or delete the existing GitHub data folders when deploying a
website update: merge the website code while retaining the repository data.


## Version 116: Exclude Affine group sources from Parameter sets

The `update_parameter_sets.py` source selection excludes both
`Flag-transitive/Affine groups/` and `Block-transitive/Affine groups/`, including
explicit source-file overrides. Affine-source group links and design counts do
not contribute to either Parameter sets page. The non-overlapping count priority
is Transitive All designs, then Primitive All designs, then the named group-type
files. All other pages, the Affine source data and the automated build workflow
remain unchanged. Website update archives exclude the root GAP data folders.

## Version 117: Degree-based Parameter sets table selection

For Transitive and Primitive group files, Parameter sets now independently
selects the data tables by their availability:

- Parameter sets and group identifiers: **Reduced designs**, then **All
  designs**, then **Non-isomorphic designs**.
- Number of designs: **Non-isomorphic designs**, then **Reduced designs**,
  then **All designs**.

The choice is made once per source file, not separately for each parameter set.
An existing empty summary table is not treated as missing. The selected
summaries must cover the same parameter sets; otherwise the build reports a
data-consistency error rather than assigning counts incorrectly.

The existing non-overlapping source-count priority (Transitive, then
Primitive, then named group categories) remains unchanged, as does the
treatment of named group-category files. Search the database, the Parameter
sets page layout and remarks, and the automatic build workflow are unchanged.
Update ZIPs continue to exclude the root GAP data folders.
