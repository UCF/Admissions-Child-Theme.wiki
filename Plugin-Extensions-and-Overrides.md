The Admissions Child Theme provides built-in compatibility for the plugins listed below.  The extensions or overrides provided by this theme are also noted:

## [UCF Degree Search Plugin](https://github.com/UCF/UCF-Degree-Search-Plugin)
- Overrides how degrees returned by the `[ucf-external-degree-list]` shortcode are sorted: college aliases are added to results grouped by college, so that results omit "College of" from the beginning of each college name.
- Adds the "twocol" layout for the `[ucf-external-degree-list]` shortcode, which displays grouped degree results in two columns:

  **Example usage:**

  `[ucf-external-degree-list program_types="bachelor" layout="twocol" sort_by="colleges"]`

  ![Two column external degree list example](img/external-degree-list-twocol.jpg)

## [Advanced Custom Fields PRO](https://www.advancedcustomfields.com/)
- Adds a custom ACF WYSIWYG toolbar called 'Inline Text' that only includes simple inline text formatting tools and link insertion/deletion.  This toolbar is used on the Two Column page template's "Lead Text" meta field.

  ![Inline Text WYSIWYG example](img/acf-inline-text-wysiwyg.jpg)