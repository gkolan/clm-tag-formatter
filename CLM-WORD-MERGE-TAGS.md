# DocuSign CLM: Word Template Merge Tags

**Goal:** a complete reference of every merge tag you can use in a Word Document Generation (DocGen) template in DocuSign CLM.

**Source:** DocuSign Support Center, "Document Generation in Docusign CLM" guide (bundle `uqj1643324072491`). Collected 2026-12-03; pages were last updated Jul 2025–Apr 2026. Every page used is listed under [Sources](#sources).

**Status:** All 17 tags in the official guide are covered. Open items are listed under [Gaps / to verify](#gaps--to-verify).

---

## Basics

- Every tag goes between `<# ... #>`, for example `<# <Content Select="//Name"/> #>`. Developer mode in Word is not required.
- Data comes from the DocGen form's XML. `Select` / `Test` values are **XPath**.
  - Absolute: `/Root/Info/Id` starts at the root. This is the most fragile form, because any change to the path breaks it.
  - Relative: `//Id` finds the node anywhere; `./Id` is relative to the current context.
  - DocuSign recommends `//` in general and `./` **inside table rows, show/hide sets, and repeating data**.
- If a tag is invalid or not recognized, an **inline error** appears in the generated document.
- **Renaming a form field changes its merge tag.** Update the template whenever a field is renamed.
- Word formatting you apply to a tag (bold, font, and so on) carries over to the merged data.
- Examples here use straight quotes (`"`). Some of DocuSign's own examples show curly quotes.

## Tag index

| # | Tag | Paired? | Purpose |
|---|-----|---------|---------|
| 1 | `Content` | no | Insert a value |
| 2 | `TableRow` | no | Repeat a table row per result |
| 3 | `TableColumn` | no | Repeat a table column per result |
| 4 | `Repeat` / `EndRepeat` | yes | Repeat a block per result |
| 5 | `Group` / `EndGroup` | yes | Group results by a key and output per group |
| 6 | `Conditional` / `EndConditional` | yes | Show or hide a block |
| 7 | `SuppressListItem` | no | Remove a bullet/number item |
| 8 | `SuppressParagraph` | no | Remove a paragraph |
| 9 | `SuppressTableRow` | no | Remove a table row |
| 10 | `SuppressTableColumn` | no | Remove a table column |
| 11 | `HTML` | no | Insert HTML (Word AltChunk) |
| 12 | `RichText` | no | Insert rich text (subset of HTML) |
| 13 | `Barcode` | no | Insert a PDF417 barcode |
| 14 | `Image` | no | Insert an image (Base64 or URL) |
| 15 | `Signature` | no | Place an eSignature anchor tag |
| 16 | `TrackedContent` / `EndTrackedContent` | yes | Wrap content in a tracked content control |

## Common attributes

These are defined once here; the tag sections below refer back to them.

| Attribute | Meaning |
|-----------|---------|
| `Select` | XPath for the data. Supports full XPath, including `text()`, `concat()`, `count()`, `contains()`, `number()`, `not()`, and `[ ]` predicates for filtering. |
| `Optional` | `true`/`false`, case-sensitive ("Sharp Suppression"). With `true`, a tag that finds no data is removed. With `false`, an error is inserted. The default is `false`, except for `Group`, where it is `true`. |
| `Tag` | Any string, set on `Repeat`, `TableRow`, or `TableColumn`. It names that loop's context. |
| `TagRef` | Points to a `Tag`. The `Select` then runs relative to that named loop instead of the nearest one, which lets you read data from further up the tree. Absolute XPath ignores it. |
| `TrackName` | Term tracking: wraps the output in a content control so changes can be tracked in later versions. The written rule says it may contain only letters, digits, spaces, and periods, must start with a letter, and must not start with `XML`. DocuSign's own example below uses an underscore (`Customer_Name`), so underscores are accepted in practice; the formatter allows them. DocuSign says to contact Professional Services or Customer Success to enable it. |
| `Deletable` / `Hidden` / `Editable` | Apply only when `TrackName` is set. Defaults: `true` / `false` / `true`. |
| `Match` / `NotMatch` | Compared against the `Select` value. You must use exactly one of them. `NotMatch=""` means "has any value"; `Match=""` means "has no value". |
| `Test` | An XPath that evaluates to a boolean. Use it instead of `Select` with `Match`/`NotMatch`. |

---

## 1. Content

Inserts a value from the XML data.

Attributes: `Select`, `Optional`, `TagRef`, `TrackName` (+ `Deletable`/`Hidden`/`Editable`)

```
<# <Content Select="//Customer_Name" Optional="true"/> #>
<# <Content Select="//Customer_Name" TrackName="Customer_Name" Optional="true"/> #>
<# <Content Select="//Customer/Customer_Name" Optional="true"/> #>
<# <Content Select="./Customer_Name" Optional="true"/> #>          (inside Repeat/TableRow)
```

## 2. TableRow

Put the tag at the **start of the first cell** of the template row. That row is copied once per `Select` result and then removed. Rows can be filtered with a `[ ]` predicate. Multiple `TableRow` tags per table are allowed, and you can nest one by placing a table inside a cell.

Attributes: `Select`, `Tag`, `TagRef`, `TrackName`

- A table cannot contain both `TableRow` and `TableColumn`; doing so produces an error.

```
<# <TableRow Select="//Signatory" Tag="Sig"/> #>  |  <# <Content Select="./Name"/> #>  |  <# <Content Select="./Title"/> #>
```

## 3. TableColumn

Put the tag in the **first row** of the template column. That column is copied once per `Select` result.

Attributes: `Select`, `Tag`, `TagRef`, `TrackName`

- A table cannot contain both `TableRow` and `TableColumn`.
- Word allows at most **63 columns**. Output with more columns causes an error.

## 4. Repeat / EndRepeat

Repeats the content between the two tags once per `Select` result. `Select` paths inside the block are relative to the current item. Repeat blocks can be nested.

Attributes: `Select`, `Optional`, `Tag`, `TagRef`, `TrackName`

Two placements are allowed; anything else causes an error:
1. Each tag in a paragraph by itself, with the repeated content in the paragraphs between them, or
2. Both tags in the same paragraph, with the content between them.

```
<# <Repeat Select="Person" Tag="Person"/> #>
Name: <# <Content Select="Name" TagRef="Person"/> #>
  <# <Repeat Select="Company" Tag="Company"/> #>
  Company: <# <Content Select="Name" TagRef="Company"/> #>
    <# <Repeat Select="Product" Tag="Product"/> #>
    Product: <# <Content Select="." TagRef="Product"/> #>
    Founder: <# <Content Select="Name" TagRef="Person"/> #>
    <# <EndRepeat/> #>
  <# <EndRepeat/> #>
<# <EndRepeat/> #>
```

## 5. Group / EndGroup

Groups the `Select` results by the `By` key and outputs the block once per group.

Attributes: `Select`, `By` (XPath relative to a single result), `Optional` (default **true**: if nothing is found, the block is hidden)

Two reserved nodes are available inside the block. These names must not appear anywhere in your source data:
- `./GroupName`: the current group's key
- `./GroupItems`: the items in the current group

If you use absolute XPath inside a Group, the original order of the data is not guaranteed.

```
<# <Group Select="//LineItem" By="./Category"/> #>
Category: <# <Content Select="./GroupName"/> #>
<# <Repeat Select="./GroupItems"/> #> - <# <Content Select="./Name"/> #><# <EndRepeat/> #>
<# <EndGroup/> #>
```
*(This example is assembled from the documented attributes; the DocuSign page has no example.)*

## 6. Conditional / EndConditional

Shows the content between the tags only when the condition is true. Conditionals can be nested. The placement rules are the same as for Repeat. According to the DocuSign trainer tips post, conditional tags can't be copied from the CLM Merge Tags tab; you have to type them.

Attributes: `Select` + `Match`/`NotMatch`, **or** `Test`; also `TagRef`

| Condition | Select + Match/NotMatch | Test |
|---|---|---|
| Field1 = Value1 | `Select="//Field1" Match="Value1"` | `Test="//Field1[text()='Value1']"` |
| Field1 ≠ Value1 | `Select="//Field1" NotMatch="Value1"` | `Test="not(//Field1[text()='Value1'])"` |
| Field1 has any value | `Select="//Field1" NotMatch=""` | `Test="//Field1"` |
| Field1 is empty/missing | `Select="//Field1" Match=""` | `Test="not(//Field1)"` |
| Field1 contains Value1 | — | `Test="//Field1[contains(text(),'Value1')]"` |
| Field1 doesn't contain Value1 | — | `Test="not(contains(//Field1/text(),'Value1'))"` |
| Field1 = V1 **or** V2 | `Select="//Field1[text()='V1' or text()='V2']" NotMatch=""` | `Test="//Field1[text()='V1' or text()='V2']"` |
| Field1 = V1 **and** Field2 = V2 | `Select="concat(//Field1,'\|',//Field2)" Match="V1\|V2"` | `Test="//Field1[text()='V1'] and //Field2[text()='V2']"` |
| No `<Node>` elements | `Select="count(//Node)" Match="0"` | `Test="not(//Node)"` ¹ |
| Field1 > 1 | — | `Test="number(//Field1) > 1"` |
| Checkbox1 checked | — | `Test="//Checkbox1/text()"` |
| Checkbox1 and Checkbox2 checked | — | `Test="//Checkbox1/text() and //Checkbox2/text()"` |
| Checkbox1 checked, Checkbox2 not | — | `Test="//Checkbox1/text() and not(//Checkbox2/text())"` |

¹ DocuSign's page shows `Test="//Node"` for this case, which tests the opposite (that the nodes exist). `not(//Node)` is the correct form.

```
<# <Conditional Select="//Field1" Match="Value1"/> #>
Shown when Field1 = Value1
<# <Conditional Select="//Field2" Match="Value2"/> #>
Shown when both match
<# <EndConditional/> #>
<# <EndConditional/> #>

Inline: <# <Conditional Test="//Checkbox1/text()"/> #>Checkbox1 is checked<# <EndConditional/> #>
```

## 7–10. Suppress tags

These four tags use the same condition attributes as Conditional (`Select` + `Match`/`NotMatch`, or `Test`, plus `TagRef`). The difference: **when the condition is true, the element is REMOVED.** This is the reverse of Conditional, which shows content when the condition is true.

| Tag | Must be inside | Removes |
|-----|----------------|---------|
| `SuppressListItem` | a bulleted/numbered list | that list item and its text. If the tag is placed mid-item, only the text after the tag is removed. |
| `SuppressParagraph` | a paragraph | the paragraph, including its line breaks |
| `SuppressTableRow` | a table | the row; if every row is removed, the whole table |
| `SuppressTableColumn` | a table | the column; if every column is removed, the whole table |

```
1. <# <SuppressListItem Select="Suppress" Match="True"/> #>Training
<# <SuppressParagraph Select="Suppress" Match="True"/> #>Administrative user training shall be included...
<# <SuppressTableRow Select="Suppress" Match="True"/> #>   (first cell of the row)
<# <SuppressTableColumn Test="not(//ShowDiscount)"/> #>
```

The `SuppressTableColumn` line is assembled from the documented attributes; its DocuSign page has no example.

`SuppressTableRow` caveat: Doc Launcher's **Add Total** and **Count the Number of Rows** are calculated before the merge, so they still include suppressed rows. To get correct numbers, compute the total with a `Content` + XPath (for example `sum()` or `count()` with a filter), or filter the rows in the form.

## 11. HTML

Inserts HTML using Word's AltChunk (converted to WordprocessingML). It works **only at paragraph level**, not inside a paragraph, table, or list. DocuSign recommends `RichText` instead for complex content.

Attributes: `Select` (a full HTML document or a snippet), `Optional`

```
<# <HTML Select="//Terms_Html" Optional="true"/> #>
```

## 12. RichText

Inserts HTML by translating each supported tag into Word formatting. It can be placed **anywhere**: inline, in its own paragraph, or in a list. Unsupported HTML tags are dropped.

Attributes: `Select`, `Optional`, `TagRef`, `TrackName`

- Supported HTML: `a b br div del em i img li ol p span strike strong sup u ul`
- Supported inline CSS: `background-color color font-family font-size margin-left text-align`
- Placement:
  - In its own paragraph, the output replaces that paragraph.
  - Mid-paragraph, the first paragraph of the output merges into the surrounding text; later paragraphs become new paragraphs, and any text that followed the tag is appended to the last one.
  - In a list, the output becomes list items that keep the list's style.
  - For a list in the HTML to start as a real bullet, put the tag on its own line.

```
<# <RichText Select="//Special_Terms" Optional="true"/> #>
```

## 13. Barcode

Generates a **PDF417** barcode image from the selected data.

Attributes: `Select`, `Optional`, `Width` (inches; the height scales with the amount of data), `TagRef`

```
<# <Barcode Select="//Contract_Number" Width="2" Optional="true"/> #>
```

## 14. Image

Inserts an image from **Base64** data or a **public URL**. Supported formats: BMP, GIF, EXIF, JPG, PNG, TIFF.

Attributes: `Select`, `Optional`, `Width`, `Height` (inches; set them to match the image's resolution to avoid blur), `TagRef`

```
<# <Image Select="string('https://example.com/logo.png')" Height="2" Width="6" Optional="true"/> #>
<# <Image Select="/Opportunity/SalesforceFieldImage__c" Height="2" Width="4" Optional="true"/> #>
<# <Image Select="//Internal_Signature" Height="1" Width="2" Optional="true"/> #>
```

## 15. Signature

Places an eSignature **anchor text** placeholder in the document.

Attributes: `Placeholder` (the anchor text), `Hidden` (`true` renders the text in the background color)

```
<# <Signature Placeholder="\s1\" Hidden="true"/> #>
```

The DocuSign page renders this example as `"\s1\\"`; `\s1\` is the standard anchor form.

## 16. TrackedContent / EndTrackedContent

Wraps static content or other tags in a tracked content control. It's an alternative to putting `TrackName` on individual tags.

Attributes: `TrackName` (required), `Title` (label shown in CLM and on the content control), `Deletable` (default true), `Hidden` (default false), `Editable` (default true)

```
<# <TrackedContent TrackName="CompanyName" Title="Company Name" Hidden="true" Deletable="true" Editable="true"/> #>
...content or other tags...
<# <EndTrackedContent/> #>
```

---

## Gaps / to verify

- [ ] **Date/number formatting.** No official page covers it. Check whether the DocGen form field settings handle it, or test XPath functions such as `format-number` and `substring` in your tenant.
- [ ] **Community-reported pitfalls.** Users report needing `NotMatch` instead of `Match` in some `SuppressTableRow` cases, and that conditionals inside tables can split across pages.
- [ ] **Salesforce Doc Launcher.** It uses the same tag engine, with Salesforce object paths such as `/Opportunity/Field__c`. Confirm your root node.
- [ ] Test each tag in a sandbox template and record what actually renders.

## Sources

Base URL: `https://support.docusign.com/s/document-item?bundleId=uqj1643324072491&topicId=<id>`

| Page | topicId |
|------|---------|
| Word Template Merge Tags (overview) | `uno1576795541214.html` |
| Content | `clj1674491157243.html` |
| TableRow | `hmr1674492942397.html` |
| TableColumn | `yfe1674493823959.html` |
| Repeat / EndRepeat | `mmk1674495733090.html` |
| Group / EndGroup | `yjq1674496593825.html` |
| Conditional / EndConditional | `zyb1674499096426.html` |
| SuppressListItem | `yjt1674502544784.html` |
| SuppressParagraph | `tsc1674503165202.html` |
| SuppressTableRow | `syq1674503400061.html` |
| SuppressTableColumn | `ydl1674504186419.html` |
| HTML | `dta1674504486693.html` |
| RichText | `czv1674505847632.html` |
| Barcode | `old1674508153630.html` |
| Image | `yoi1674508727766.html` |
| Signature | `oge1674509770746.html` |
| TrackedContent | `tfj1674510359018.html` |

Community: [Trainer Tips: Conditional Merge Tags](https://community.docusign.com/tips-from-docusign-155/docusign-trainer-tips-how-to-use-conditional-merge-tags-22309) · [SuppressTableRow thread](https://community.docusign.com/integrations-extensions-176/need-assistance-with-suppresstablerow-merge-tag-22234)
