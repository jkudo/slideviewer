# decks/

Place your PowerPoint source files directly under `decks/`.

Supported files:
- `.ppt`
- `.pptx`

On GitHub Actions deployment, each source file is converted into:
- `decks/pdfs/<deck>.pdf`
- `decks/images/<deck>/<deck>-N.jpg`

These generated files are published in the Pages artifact, not committed to this repository.

## Keeping the original fonts

Decks are converted with LibreOffice on a GitHub-hosted Windows runner. Fonts that ship with Windows
(such as 游ゴシック and メイリオ) can be used, but fonts that come with Office (such as HG創英角ポップ体 and HG行書体)
and Microsoft 365 cloud fonts are not installed, so those are replaced. LibreOffice may also lay out text
slightly differently from PowerPoint. The build log step "List installed Japanese fonts" shows which fonts are available.

To keep the exact look, export a PDF from PowerPoint (`File > Export > PDF`) and commit it next to the source
with the same name, e.g. `decks/Slidedemo2.pptx` + `decks/Slidedemo2.pdf`.
When the PDF exists, it is used as-is instead of the LibreOffice conversion.
