## Accessible physics handouts

As a state government institution serving a population greater than 50,000 (Massachusetts), all public- and student-facing online material posted by UMass Amherst must meet WCAG 2.1 Level AA accessibility standards by April 26, 2027. UMass, like other institutions, provides [guidance on making materials accessible](https://www.umass.edu/accessibility/titleII) which should be consulted first. However physics instructors like me use field-specific teaching materials that will need to be made accessible:

- LaTex-sourced materials, used for their excellent equation and scientific character formatting.

- Jupyter notebooks (including Google Colab notebooks), used to for their ability to intersperse markdown cells containing Latex formulas and code cells along with the code output.

- Raw code files (.py, .c, .cpp, etc. files) - these are already considered accessible, as modern screen readers are well-equipped to deal with them.

- Powerpoint and similar slides-type files - these are not specific to physics, but must be made accessible or converted to  a different format (what I recommend)

This repo is a sort of "cheat sheet" written as I figured out ways of making these types of material accessible. The main document with this information is **docs/accessible-phyiscs-handouts.html** in this repo.  Topics **INTENDED TO BE** covered:

- Some pertinent aspects of the the accessibility requirements, and checking documents for accessibility.

- Editing MS Word (.docx) and LibreOffice Writer (.odt) document files and using the necessary output conversion to produce accessible PDF files.

- Loading the needed package and otherwise modifying Latex (.tex) source files so they can be used to produce accessible PDF files.

- Using Quarto to produce accessible HTML files from Jupyter Notebook / Google Colab (.ipynb) files.

- Using  Powerpoint (.pptx) or Libreoffice Impress (.odp) slide presentation file (which is typically quite inaccessible) to create a Quarto Markdown (.qmd) file

- Using Quarto to create a quarto markdown (.qmd) from a Powerpoint (.pptx) or Libreoffice Impress (.odp) slide presentation file (typically quite inaccessible). The .qmd file can be edited for accessibility and then used for future edits of the presentation, and used to output HTML files for giving the presentation and for accessibly posting.

- (Optional, more advanced topic) Setting up a Git repo (like this one!) with a Makefile to automatically regenerate accessible PDF and HTML files for posting  when the source  .docx/.odt, .tex, .ipynb, or .qmd files are edited, and (only for public repos) hosting the resulting PDF and HTML files on GitHub Pages.

### License

This work is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/).
