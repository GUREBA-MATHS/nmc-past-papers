# NMC Olympiad Past Papers · Gureba

A free archive of the original question papers of the Nigerian Mathematics and Science Olympiads,
set by the National Mathematical Centre (NMC), Abuja, from 2013 to 2021/22.
**Gureba** – from a maths teacher.

- 103 question papers (plus 3 extra versions) in 9 subjects: Junior and Senior Maths, Physics, Chemistry,
  Biology, Junior Science, Informatics, Junior and Senior Informatics
- 1st and 2nd rounds, organised by subject, season and round
- Read online, search inside all 725 pages, copy a ready-made reference for each paper
- One complete PDF book per subject in `books/`, with a clickable contents page and bookmarks

## What is in this folder

| Path | Contents |
| --- | --- |
| `index.html` | The whole website in one file. It also works offline when opened from this folder. |
| `question-bank/` | The NMC Olympiad Archive: 3241 questions with checked answers and worked solutions (one file) |
| `papers/<season>/` | 106 single papers as PDF. Each file name starts with the exam date: `DD-MM-YYYY-NMC-season-round-subject.pdf`. A date of `00-00` means that no date is printed on the surviving copy. |
| `books/` | 9 subject books as PDF |
| `thumbs.jpg` | First-page previews used by the website (one image) |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |

## Publish on GitHub Pages

1. Create a new public repository in the organisation, for example `nmc-past-papers`.
2. Upload everything in this folder, including `.nojekyll`.
   - **GitHub Desktop or git (recommended):** clone the empty repository, copy this folder's contents into it,
     commit and push. The folder is about 210 MB; no single file is over 25 MB.
   - **Browser upload:** GitHub accepts at most 100 files per upload, so upload in two goes:
     (1) `index.html`, `README.md`, `.nojekyll`, `thumbs.jpg`, `books/` and `papers/2013` to `papers/2015-16`;
     (2) `papers/2016-17` to `papers/2021-22`. Drag the folders themselves so that the folder structure is kept.
3. Open **Settings → Pages**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
4. After a minute the site is live at `https://<organisation>.github.io/nmc-past-papers/`.

## Notes

Scanned papers were straightened, split into single pages and cleaned of pen marks where possible. Typed papers
were laid out on A4 in their original question order. The questions are unchanged. Notes on individual papers
(missing pages, misprinted dates, uncertain seasons) are shown on each paper's page and on the About page.

The questions are the work of the National Mathematical Centre, Abuja. This is an independent educational archive,
not an official NMC publication.
